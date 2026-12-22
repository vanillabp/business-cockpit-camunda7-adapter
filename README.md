![VanillaBP](./readme/vanillabp-headline.png)

# VanillaBP Business Cockpit adapter for Camunda 7

[![Apache License V.2](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](./LICENSE)

Spring Boot [![Coverage](https://img.shields.io/badge/dynamic/regex?url=https%3A%2F%2Fvanillabp.github.io%2Fbusiness-cockpit-camunda7-adapter%2Fspring-boot-report%2Findex.html&search=Total.*%3F.([0-9]%2B)[^0-9]*%3F%25&replace=%241%25&flags=m&label=Coverage&color=green&cacheSeconds=60)](https://vanillabp.github.io/business-cockpit-camunda7-adapter/spring-boot-report)<br>
Quarkus [![Coverage](https://img.shields.io/badge/dynamic/regex?url=https%3A%2F%2Fvanillabp.github.io%2Fbusiness-cockpit-camunda7-adapter%2Fquarkus-report%2Findex.html&search=Total.*%3F.([0-9]%2B)[^0-9]*%3F%25&replace=%241%25&flags=m&label=Coverage&color=green&cacheSeconds=60)](https://vanillabp.github.io/business-cockpit-camunda7-adapter/quarkus-report)

This repository holds the [VanillaBP Business Cockpit](https://github.com/vanillabp/business-cockpit)
integration for [Camunda 7](https://docs.camunda.org/), built as an extension of
[VanillaBP](https://www.vanillabp.io) Version 2. The cockpit shows user tasks and business cases
to business staff, so it has to learn what happens inside the workflow engine. This adapter is the
half which runs in the workflow application. It watches the user-task and workflow lifecycle in the
embedded Camunda 7 engine, asks the application for the business details of what it saw, and hands
the result to the cockpit server.

1. [Status](#status)<br>
   What the extension does today and what it builds on.
2. [What is here](#what-is-here)<br>
   The modules and what each one holds.
3. [What is deliberately absent](#what-is-deliberately-absent)<br>
   What the extension does not do, and why.
4. [Building](#building)<br>
   How to build and test locally.
5. [Test coverage](#test-coverage)<br>
   Where the coverage reports are and where the build breaks.
6. [What CI runs](#what-ci-runs)<br>
   The workflows and the checks of a pull request.
7. [Noteworthy & Contributors](#noteworthy--contributors)<br>
   Who develops VanillaBP.
8. [License](#license)<br>
   The license of the code.

## Status

The extension is here and runs on both platforms against a real embedded Camunda 7 engine. It
builds on the extension SPI of `adapter-platform-integration` and on the cockpit's
`extensions-commons`, both of which are still snapshots, so this repository is one too. The
Version 1 adapter is still where it always was, as `adapters/camunda7` of the
[business-cockpit](https://github.com/vanillabp/business-cockpit) repository, and it stays there
until the cockpit switches to VanillaBP 2. Nothing of it was moved here: this repository starts
from the extension, so its history never carries the Version 1 shape.

## What is here

The extension is split the way every VanillaBP adapter repository is split. The artifacts keep the
repository name as their prefix, so a jar of this repository is never mistaken for a jar of the
VanillaBP Camunda 7 adapter it plugs into.

|         Module         |                       Artifact                        |                                   What is in it                                    |
|------------------------|-------------------------------------------------------|------------------------------------------------------------------------------------|
| `core`                 | `businesscockpit-camunda7-adapter`                    | Everything which needs neither Spring nor Quarkus                                  |
| `spring-boot`          | `businesscockpit-camunda7-adapter-spring-boot`        | One auto-configuration, one bean registrar, the tests against a booted application |
| `quarkus/runtime`      | `businesscockpit-camunda7-adapter-quarkus`            | One CDI producer doing what the auto-configuration does                            |
| `quarkus/deployment`   | `businesscockpit-camunda7-adapter-quarkus-deployment` | One build step, and the tests running the extension inside a Quarkus application   |
| `test-coverage-report` | not published                                         | The per-platform JaCoCo aggregation and the gate judging it                        |

What the core does, class by class:

- `Camunda7CockpitWiring` takes part in VanillaBP's deployment pipeline for a workflow module which
  runs on Camunda 7, and remembers which BPMN processes were deployed.
- `Camunda7WorkflowProcesses` is that memory. It is also the way back: an engine reports
  identifiers of its own, and this class says which workflow module and which plain process id the
  application meant by them.
- `Camunda7CockpitCustomizer` is what the Camunda 7 adapter asks per configured adapter id. It
  contributes the parse listener and the history event handler of that engine. It also ends the boot
  of an engine whose history level writes none of what the cockpit reads back.
- `Camunda7UserTaskParseListener` attaches `Camunda7UserTaskListener` to every user task, as a
  built-in listener of all four task events.
- `Camunda7WorkflowHistoryHandler` turns the engine's process-instance history events into the
  cockpit's workflow events. An update which suspends or activates an instance becomes a suspension
  or an activation of every open user task of the instance and of its workflow. The engine calls no
  task listener for that.
- `Camunda7CockpitEvents` is what both of them report through. It builds the identifiers and hands
  the event to the cockpit. The cockpit builds the report right away and writes one outbox entry.
- `Camunda7EventBeingReported` holds what the engine handed over while that report is built. It is
  how the bridge answers out of the event instead of querying an engine which cannot answer yet.
- `Camunda7CockpitBridge` answers everything the cockpit asks about a task or a workflow. At an
  event it answers out of the event. Where the application asks, through `BusinessCockpitService`,
  it queries the engine for the state of now.
- `Camunda7Scope` is how the extension asks what an engine calls things, rather than building a
  prefix or a tenant of its own. Two of those answers are the Camunda 7 adapter's: the tenant a
  workflow module was deployed under, and whether the engine's work runs in the caller's
  transaction. The extension reads both per configured adapter id. The version of a deployed
  process comes from there too, because the listeners and the bridge have to name one deployment
  the same way.

The decisions these classes rest on are numbered in [`DECISIONS.md`](./DECISIONS.md), and what a
user of this extension has to know is in the
[wiki](https://github.com/vanillabp/business-cockpit-camunda7-adapter/wiki).

## What is deliberately absent

This extension rewrites no model. On an embedded engine a listener is attached while the engine
parses a model rather than written into the file, so the BPMN in your repository and the BPMN the
engine gets are the same.

It has no persistence of its own either. Version 1 kept a table about the workflows it had seen.
What the cockpit needs is read from the engine when it is needed, and what has to survive a crash
is the outbox entry VanillaBP already provides. Which outbox store that entry goes into is
VanillaBP's answer rather than this half's. An event names a workflow module, a BPMN process and a
serialized id, and the entry lands in the store the matching aggregate's transaction reaches. An
application whose aggregates live in two persistences therefore needs nothing extra here.

And it has no configuration key of its own. What this half has to know about an engine it asks the
Camunda 7 adapter: the tenant a workflow module was deployed under, and whether the outbox entry
can share the engine's transaction. The adapter acts on both answers itself, so the extension
cannot disagree with the engine it listens to. Because this half announces no key to
`extensions-commons` (`AdapterCockpitKeys`), the cockpit's neutral half refuses every key at
`vanillabp.adapters.<adapter-id>.cockpit` and below. `Camunda7KeyAtTheAdapterRefusedTest` holds that
on both platforms.

So the Spring Boot jar ships no configuration metadata, the file an IDE reads to offer the keys in
`application.yaml`. The keys an application writes for the cockpit come from two other jars. The
Camunda 7 adapter's Spring Boot jar describes `vanillabp.adapters.<adapter-id>.*`. The keys below
`vanillabp.cockpit` belong to the cockpit's `extensions-commons`, and its Spring Boot jar describes
them. When this half reads a key of its own one day, it gets the configuration processor, a
hand-written `additional-spring-configuration-metadata.json` and an `EveryKeyIsKnownToTheIdeTest`,
the way `extensions-commons` has them.

## Building

```bash
mvn install
```

`install` and not `install verify`: `install` runs every phase `verify` has, and naming both walks
two lifecycles per module. It has to be `install` rather than `package`, because the Quarkus tests
load the modules of this repository from the local Maven repository.

The tests boot real applications on both platforms: a Spring Boot context and a Quarkus application,
each with an embedded Camunda 7 engine on H2, a cockpit server the test runs itself and the outbox
in between. No BPMS double and no mock of the engine, because what is under test is exactly the
part which touches the engine.

The build reads the snapshots of the platform, of the cockpit and of the Camunda 7 adapter from the
snapshot repository of Maven Central, `https://central.sonatype.com/repository/maven-snapshots/`.
The parent `io.vanillabp:release-parent` names that repository, and reading it needs no login.

Snapshots of this repository go to the snapshot repository of Maven Central through the pipeline
described below, and releases go to Maven Central under the groupId `io.vanillabp.businesscockpit`,
like the rest of the Business Cockpit.

The POMs which go out are flattened. Each one names every version itself and has no parent, so
an application needs nothing else of this repository to resolve it. The parent POMs
`businesscockpit-camunda7-adapter-parent`, `businesscockpit-camunda7-adapter-spring-boot-parent`
and `businesscockpit-camunda7-adapter-quarkus-parent` are not uploaded to Maven Central.

## Test coverage

`mvn install` writes one aggregated JaCoCo report per platform:

1. Spring Boot, over `core` and `spring-boot`, into `test-coverage-report/spring-boot/report`
2. Quarkus, over `core`, `quarkus/runtime` and `quarkus/deployment`, into
   `test-coverage-report/quarkus/report`

Coverage is measured separately per platform, because the tests of one platform never run the
other platform's code. The core is in both reports. If one platform never reaches a class of the
core, that platform never runs the feature of that class. Click a badge at the top of this page to open the
published report.

The last module of the reactor is `test-coverage-report/coverage-gate`. It reads both reports and
breaks the build when a platform is below its threshold in the root POM. The thresholds are
`coverage.threshold.spring-boot` and `coverage.threshold.quarkus`, in percent of covered
instructions. That is the number the badges show. Both hold 85, the number every VanillaBP
repository stops at. 85 is not the target. The rule is `coverage.rule` in the same POM, 90 per
platform, so a report between 85 and 90 passes the build and still names a gap. The gate marks a
gap which has grown too big to carry, so nobody edits it to make a build pass. The gate also
compares every module which writes a `jacoco.exec` with the two aggregates. So nobody can add a
module to the build and forget to add it to a report. `CoverageGateTest` is where all of that
happens.

The gate reports what it measured on every run, green ones included, so it is the one test class
of this repository which prints while it passes. The angle brackets stand for the numbers of the
run:

```
coverage gate | Spring Boot: <percent> % instructions (<missed> of <total> missed) | at the rule of 90 %
coverage gate | Quarkus: <percent> % instructions (<missed> of <total> missed) | <gap> points below the rule of 90 %, build breaks below 85 %
```

The reports are written in the `verify` phase, so a run which stops at `package` never gets there.
`mvn package` checks no threshold at all. The gate then prints a line per platform which says that
the coverage was not checked, and it reports those two tests as skipped. It does not fail over a
file the run could not have written.

## What CI runs

`build.yaml` builds and tests a pull request, in a group per pull request, so an open pull request
never takes the waiting run of another one out. Its job `readme-toc-check` runs the shared check of
[maven-release-parent](https://github.com/vanillabp/maven-release-parent). It fails a README with
four or more `##` sections and no table of contents at its top. It does not check the anchors.

`dependency-review.yaml` compares the dependencies of a pull request with those of `main`. It fails
when the pull request brings in a dependency with a known vulnerability of severity high or
critical.

`publish-snapshots.yaml` publishes the snapshot, and only for a push to `main`. The
snapshot artifacts share their coordinates, so what the other repositories compile against has to
be what `main` holds. It runs in a group of its own, one publish at a time. A publish which is
already running is never cancelled, because two runs publishing at the same time would overwrite
each other.

`release.yaml` is started by hand and publishes to Maven Central from a release branch. It runs no
tests: it refuses a commit which has not passed all of them before. It can be started on a hotfix
branch too. Start `build.yaml` there first, which tests and publishes nothing. The pull request with
the next version goes to the branch the release was started on. A release deploys no snapshot, so it
can run beside a publish.

`nightly-build.yaml` runs `build.yaml` on `main` once a night, with the newest snapshots. So a
`main` which a new snapshot of the platform or of the cockpit breaks is seen, even when nobody
pushed here. It publishes nothing. It waits for a publish which is running or waiting, and then
joins the publish's group, so it never takes the place of a waiting publish. A red night becomes
one issue with the label `nightly-build`, and a night which is still red is a comment on that
issue. A green night after a red one is a comment too, and somebody closes the issue by hand.

`main-build-issue.yaml` does the same for a red publish of `main` after a push. It opens one issue
with the label `main-build`, which names the trigger and links the run. A further red push is a
comment on it, and so is a green one. A red night and a red push within 24 hours of each other
share one issue.

`publish-snapshots.yaml` also publishes the two coverage reports to GitHub Pages, and the badges at
the top of this page link there. `deploy` runs every phase the pull-request build runs, so the
number covers the whole test suite. On both platforms the tests boot a real application against an
embedded Camunda 7 engine.

## Noteworthy & Contributors

[VanillaBP](https://www.github.com/vanillabp/spi-for-java) was developed by
[Phactum](https://www.phactum.at) with the intention of giving back to the community as it has
benefited the community in the past.

![Phactum](./readme/phactum.png)

## License

Copyright 2026 Phactum Softwareentwicklung GmbH

Licensed under the Apache License, Version 2.0
