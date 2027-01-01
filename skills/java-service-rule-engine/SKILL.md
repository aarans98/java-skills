---
name: java-service-rule-engine
description: How to implement a rule engine in this Java Javalin service - Rule interface, WorkFlow enum, individual rule classes, RuleWorkFlowProvider factory, RuleExecutor, and wiring. Use when adding validation rules or new workflows.
---

# Java Service Rule Engine

The rule engine validates a domain object against an ordered list of rules for a given workflow.
It short-circuits on the first failure and returns `Result<T>`.
Base package in examples: `com.example.service`.

Read `java-service-bootstrap` first for folder layout and wiring.
Read `java-service-components` for `Result<T>`.

---

## 1. Package layout

```
ruleengine/
  models/
    WorkFlow.java               # enum of named workflows
  rules/
    Rule.java                   # interface
    SomeBusinessRule.java       # one class per rule
  factory/
    RuleWorkFlowProvider.java   # maps WorkFlow → List<Rule>
  service/
    RuleExecutor.java           # interface
    LocalRuleExecutor.java      # implementation
```

---

## 2. WorkFlow enum

Each value names a distinct business operation that has its own set of rules.

```java
package com.example.service.ruleengine.models;

public enum WorkFlow {
    CREATE,
    UPDATE,
    CANCEL,
    PROCESS
}
```

Add a value only for an operation that needs a different set of rules from all existing ones.

---

## 3. Rule interface

```java
package com.example.service.ruleengine.rules;

import com.example.service.model.Result;
import com.example.service.model.Item;

public interface Rule {
    Result<Item> evaluate(Item item);
}
```

Rules:
- `evaluate` never throws for expected failures. Return `Result.withError(...)`.
- One rule, one check. Do not combine unrelated checks in a single class.
- Constructor-inject external dependencies (clients, config values). Stateless checks need no fields.

---

## 4. Individual rule classes

### Stateless rule (no dependencies)

```java
package com.example.service.ruleengine.rules;

import com.example.service.model.Item;
import com.example.service.model.Result;

public class ItemIsNotExpiredRule implements Rule {

    @Override
    public Result<Item> evaluate(Item item) {
        if (item.isExpired()) {
            return Result.withError(ErrorUtils.malformedDataError("item.status", "Item has expired"));
        }
        return Result.withData(item);
    }
}
```

### Rule with config dependency

```java
package com.example.service.ruleengine.rules;

import com.example.service.model.Item;
import com.example.service.model.Result;

public class MaxQuantityRule implements Rule {

    private final int maxAllowed;

    public MaxQuantityRule(int maxAllowed) {
        this.maxAllowed = maxAllowed;
    }

    @Override
    public Result<Item> evaluate(Item item) {
        if (item.getQuantity() > maxAllowed) {
            return Result.withError(ErrorUtils.malformedDataError(
                    "item.quantity",
                    "Quantity exceeds the allowed maximum of " + maxAllowed));
        }
        return Result.withData(item);
    }
}
```

### Rule with external client dependency

```java
package com.example.service.ruleengine.rules;

import com.example.service.client.OwnerClient;
import com.example.service.model.Item;
import com.example.service.model.Result;

public class OwnerMustBeActiveRule implements Rule {

    private final OwnerClient ownerClient;

    public OwnerMustBeActiveRule(OwnerClient ownerClient) {
        this.ownerClient = ownerClient;
    }

    @Override
    public Result<Item> evaluate(Item item) {
        Result<OwnerProfile> profile = ownerClient.getProfile(item.getOwnerId());
        if (profile.hasErrors()) {
            return Result.error(profile.getErrors());
        }
        if (!profile.getData().isActive()) {
            return Result.withError(ErrorUtils.malformedDataError(
                    "item.owner_id", "Owner account is not active"));
        }
        return Result.withData(item);
    }
}
```

---

## 5. RuleWorkFlowProvider (factory)

The provider builds all rule instances once and registers them under their workflows.
It is the only place that calls `new` on rule classes.

```java
package com.example.service.ruleengine.factory;

import com.example.service.client.OwnerClient;
import com.example.service.ruleengine.models.WorkFlow;
import com.example.service.ruleengine.rules.*;

import java.util.*;
import java.util.stream.Collectors;

import static java.util.Collections.emptyList;

public class RuleWorkFlowProvider {

    private final Map<WorkFlow, List<Rule>> workFlowRulesMap;

    public RuleWorkFlowProvider() {
        this.workFlowRulesMap = new EnumMap<>(WorkFlow.class);
    }

    public static RuleWorkFlowProvider newInstance(OwnerClient ownerClient, int maxQuantity) {
        var provider = new RuleWorkFlowProvider();

        var itemIsNotExpiredRule = new ItemIsNotExpiredRule();
        var maxQuantityRule = new MaxQuantityRule(maxQuantity);
        var ownerMustBeActiveRule = new OwnerMustBeActiveRule(ownerClient);

        provider.register(WorkFlow.CREATE,
                ownerMustBeActiveRule,
                maxQuantityRule);

        provider.register(WorkFlow.UPDATE,
                itemIsNotExpiredRule,
                ownerMustBeActiveRule,
                maxQuantityRule);

        provider.register(WorkFlow.CANCEL,
                itemIsNotExpiredRule);

        provider.register(WorkFlow.PROCESS,
                itemIsNotExpiredRule,
                ownerMustBeActiveRule);

        return provider;
    }

    private void register(WorkFlow workFlow, Rule... rules) {
        this.workFlowRulesMap.putIfAbsent(workFlow, Arrays.stream(rules)
                .filter(Objects::nonNull)
                .collect(Collectors.toUnmodifiableList()));
    }

    public List<Rule> getRulesBy(WorkFlow workFlow) {
        return this.workFlowRulesMap.getOrDefault(workFlow, emptyList());
    }
}
```

Rules:
- Build shared rule instances once and reuse across workflows. Do not call `new` inside `register`.
- `register` uses `putIfAbsent`. Registering the same workflow twice silently drops the second call. Register each workflow once.
- `getRulesBy` returns `emptyList()` for an unregistered workflow. The executor handles this gracefully (zero rules = pass).

---

## 6. RuleExecutor

### Interface

```java
package com.example.service.ruleengine.service;

import com.example.service.model.Item;
import com.example.service.model.Result;
import com.example.service.ruleengine.models.WorkFlow;

public interface RuleExecutor {
    Result<Item> execute(Item item, WorkFlow workFlow);
}
```

### LocalRuleExecutor (short-circuit implementation)

```java
package com.example.service.ruleengine.service;

import com.example.service.model.Item;
import com.example.service.model.Result;
import com.example.service.ruleengine.factory.RuleWorkFlowProvider;
import com.example.service.ruleengine.models.WorkFlow;

public class LocalRuleExecutor implements RuleExecutor {

    private final RuleWorkFlowProvider ruleWorkFlowProvider;

    public LocalRuleExecutor(RuleWorkFlowProvider ruleWorkFlowProvider) {
        this.ruleWorkFlowProvider = ruleWorkFlowProvider;
    }

    @Override
    public Result<Item> execute(Item item, WorkFlow workFlow) {
        return ruleWorkFlowProvider.getRulesBy(workFlow).stream()
                .map(rule -> rule.evaluate(item))
                .filter(Result::hasErrors)
                .findFirst()
                .orElseGet(() -> Result.withData(item));
    }
}
```

Execution model: rules run in registration order. The stream stops at the first failure.
The original `item` is returned unchanged on success.

---

## 7. Wiring in ServerFactory

`ServerFactory` is the only composition root. Build the rule engine there.

```java
// in ServerFactory.create()
int maxQuantity = Integer.parseInt(config.get(ConfigConstants.RULE_ENGINE_MAX_QUANTITY));

RuleWorkFlowProvider ruleWorkFlowProvider = RuleWorkFlowProvider.newInstance(ownerClient, maxQuantity);
RuleExecutor ruleExecutor = new LocalRuleExecutor(ruleWorkFlowProvider);

ItemService itemService = new ItemService(itemRepository, ruleExecutor, ...);
```

Rule config keys belong in `ConfigConstants`. Do not read env vars inside rule classes.

---

## 8. Calling the executor from a service

```java
public Result<Item> update(UpdateItemRequest request) {
    Result<Item> item = itemRepository.get(request.getItemId());
    if (item.hasErrors()) {
        return Result.error(item.getErrors());
    }

    Result<Item> ruleResult = ruleExecutor.execute(item.getData(), WorkFlow.UPDATE);
    if (ruleResult.hasErrors()) {
        return Result.error(ruleResult.getErrors());
    }

    return itemRepository.update(request);
}
```

Rules:
- Run the rule check before any write.
- Treat a rule failure the same as any other `Result` error — propagate it, do not translate it.

---

## 9. Checklist

- [ ] Each rule class implements exactly one check.
- [ ] `evaluate` never throws. Returns `Result.withError(...)` on failure.
- [ ] Shared rule instances are built once in `newInstance`. No `new` inside `register`.
- [ ] Each workflow is registered once. No duplicate `register` calls.
- [ ] Config values are read in `newInstance` or `ServerFactory`, not inside rule classes.
- [ ] Rule config keys live in `ConfigConstants`.
- [ ] Rules run before any write in the service.
- [ ] Unit test per rule: one test for pass, one per distinct failure branch.
