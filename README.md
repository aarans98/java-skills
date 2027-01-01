# java-skills

Claude Code skills for building Java 21 Javalin microservices (Gradle, Lombok, manual wiring, no Spring).

## Skills

| Skill | Covers |
|---|---|
| `java-service-bootstrap` | Project layout, build.gradle, bootstrap (Main, ServerFactory, Server), config, persistence, containers, thread pools, naming |
| `java-service-components` | Request path: controller, service, enricher pipeline, fetchers, contracts, transformers, interceptors |
| `java-service-external-calls` | Outbound adapters: Feign clients, Redis repository, Kafka publisher |
| `java-service-helpers` | JSON utils, validators, utils, constants, interim models |
| `java-service-errors-and-logging` | Error handling (`Result`), Logback JSON logging, MDC |
| `java-service-metrics` | StatsD/Prometheus metrics, AspectJ tracking |
| `java-service-tests` | JUnit/Mockito/WireMock conventions, integration tests against mock server |

Start with `java-service-bootstrap` when creating a new service. A per-skill "use when" index lives in [`skills/README.md`](skills/README.md).

## Install

Global (all projects):

```bash
cp -R skills/java-service-* ~/.claude/skills/
```

Or symlink each skill so edits here apply immediately:

```bash
for s in skills/java-service-*; do ln -sfn "$PWD/$s" ~/.claude/skills/$(basename "$s"); done
```

Start a new Claude Code session after installing.

## Layout

```
skills/<skill-name>/SKILL.md
```

One folder per skill, named after the skill. Each `SKILL.md` has frontmatter (`name`, `description`) and is self-contained apart from links to sibling skills.
