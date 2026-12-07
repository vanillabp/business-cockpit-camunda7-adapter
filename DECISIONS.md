# Decision log

Decisions this repository's code points at. A number is handed out once. It is never reused and
never renumbered, so a citation stays resolvable. A decision which is overturned keeps its entry.
That entry is then marked as superseded and names the entry which replaced it.

A citation in code reads `see decision 3 in the repository's DECISIONS.md`, and it names an entry of
THIS repository only. A decision the platform shares has its own entry in
`adapter-platform-integration`, written from that side. One the Business Cockpit shares has its
entry in `business-cockpit`. A pointer into another repository is the fragile kind this log exists
to avoid.

## 1. The cockpit's task listeners are built-in, and they are added after VanillaBP's

The extension attaches a listener to `create`, `update`, `complete` and `delete` of every user
task. It attaches them the way Camunda calls built-in: not as listeners of the model, but as
listeners of the parsed task definition.

Built-in is the point. An operator who reassigns or deletes a task from a task list or from the
Camunda web application asks the engine to skip the custom listeners of the model. Those listeners
belong to the process, and the operator is stepping outside it. The cockpit is not part of that
process, it is the window onto it. A window which stops updating whenever somebody acts by hand
shows a task list nobody can trust. So the four events are taken through the built-in list, which
`skipCustomListeners` does not touch.

The listeners are contributed through the Camunda 7 adapter's `parseListenersAfter`, so they run
behind the ones VanillaBP attached itself. That order matters when a task is completed. VanillaBP's
own listener runs the `@WorkflowTask` method, which may change the workflow aggregate, and the
details provider the cockpit calls afterwards is meant to see the changed one.

Both platforms have a test for it. It reads the parsed task definition of a deployed process and
checks that all four events carry a built-in listener of the cockpit, and that it is the last one.

## 2. Every user task is reported, whether or not the application enriches it - a provider still serves nothing, see decision 13, and only a claimed process counts, see decision 14

The listeners sit on every user task of every deployed process, and every event they see is
reported. A `@UserTaskDetailsProvider` for that task decides how much the cockpit is told about it.
It never decides whether the cockpit is told at all.

Version 1 did it the other way round. It looked for a provider matching the task and dropped the
event where it found none. A user task nobody had written a method for was therefore invisible in
the cockpit, and nothing said why. The cockpit's job is to show the work there is, and a task with
no title but a name from the BPMN is more useful than a task which is not there.

An application upgrading from version 1 will see tasks appear which did not appear before. The wiki
names it, under what changes for a version 1 application.

## 3. A workflow's lifecycle is read from the engine's history, and only for an instance which is a case of its own - a suspension is not an update, see decision 18

The extension learns that a workflow started, ended or was cancelled from a handler for the
engine's process-instance history events, installed next to the engine's own handler. The
alternative would be execution listeners written into every model. That means rewriting models
their author wrote, and it misses every workflow whose end nobody modelled.

History also answers the one question an end event cannot. A workflow which was terminated from
the outside never reaches an end event, and the engine records that as an end carrying a delete
reason. So `START` becomes created. An `END` with a delete reason becomes cancelled, and any other
`END` becomes completed. Anything else about the instance becomes an update.

Only an instance which is a business case of its own is reported. A root instance is one. A called
process which shares the workflow aggregate of its caller is a step of the caller's case, not a case
of its own. A called process with an aggregate of its own is a case of its own: the core starts it
as a workflow of its own and builds its aggregate, and the Camunda 7 adapter writes that aggregate's
id into the business key. This follows decision 61 of `business-cockpit`: notifications form one
group per case, and only a process with its own aggregate forms a group of its own.

**The case of an instance** is the highest instance above it which can be reached by calls that
share the aggregate. The walk goes up the call hierarchy and stops at the first caller which does not
share it. In a chain Order → Shipping → Packing, where Packing works on Shipping's aggregate and
Shipping has its own, the case of Packing is Shipping.

**The core decides which processes share an aggregate.** The extension asks
`WorkflowTaskWiring#workflowsShareTheWorkflowAggregate` with the plain process ids. The Camunda 7
adapter asks the same question for its call activities (`Camunda7CallActivities`). The extension
builds no check of its own, and it does not use `BpmsInitiatedStartInvoker#startsAWorkflowOfItsOwn`.
That answer is `true` for a process nobody declares and says nothing about the caller. A process the
application does not claim is unknown to the core and shares nothing. So a call from such a process
starts a case of its own. VanillaBP does not design for processes it did not deploy, so this is
accepted.

What follows from it:

- The history handler reports the start and the end of a root instance, and of a called instance
  which does not share its caller's aggregate. A called instance is started without a business key,
  so its start is reported once the adapter wrote the name, as decision 12 says.
- A user task names the case as `workflowId`, and the instance it sits in as `subWorkflowId` only
  where that is another one.
- The reads answering the cockpit's questions about the workflows of an aggregate leave the steps
  out. `workflowsOfAggregate` keeps a called instance which does not share its caller's aggregate.
- `userTasksOfAggregate` and `userTaskOfAggregate` answer only tasks of a process which works on the
  aggregate asked about. The business key alone does not say that. Two aggregate classes may count
  their ids alike, and then a task of a case of its own would carry the same key as the caller's
  case.

**Two ways to walk.** A report at an event walks the executions the engine holds in its running
command, because an instance started in the same command is not in the history yet. A read outside
of such a command walks the history, which still knows an instance which ended. The class is
`Camunda7BusinessCases`. Where the running command does not hold the caller of a history event,
the instance is taken as a step.

`Camunda7BusinessCasesTest` shows both walks. `Camunda7CalledProcessCaseTest` shows it on an engine:
one case calls a step on its own aggregate and a process with an aggregate of its own at the same
time. It also checks the three calls of `BusinessCockpitService` which read VanillaBP's note of the
start first (`aggregateChanged` twice and `getUserTask`), for both kinds of case.

## 4. An engine's identifiers are translated back through the deployed processes, never by parsing - only claimed processes are remembered, see decision 14

A Camunda 7 engine reports a task or a history event with the process definition key and the
tenant it stored. Both depend on the name-clash avoidance the workflow module was deployed with: a
tenant per module under `by-adapter`, a prefixed process id under `use-prefix`, neither under
`none`. Getting from there back to the workflow module and the plain BPMN process id is therefore
not a string operation.

Every process VanillaBP wires is remembered while the deployment pipeline runs, and the way back
is a lookup. For each adapter id the extension asks the adapter's own scoping helper what that
process would be called on that engine, and matches. Cutting a known prefix off a string would
work until the adapter changes how it builds one, and it would quietly mis-attribute a process id
which happens to contain the separator.

An event of a process which is not among the deployed ones is not this application's, and it is
passed over. It comes from another application on the same database, or from a process definition
of an earlier release.

## 5. The outbox entry is written in the engine's transaction, unless the engine has its own - the Quarkus paragraph superseded by decision 17

The entry reporting what the engine did belongs in the transaction that work happens in. The
cockpit then hears about a task if and only if the workflow which created it was committed, and a
rolled-back workflow leaves nothing behind.

Whether such a transaction exists is the Camunda 7 adapter's answer, not a property of this
extension. The adapter gives it as `Camunda7EngineFacts.joinsTheApplicationTransaction()`, and the
answer is the same sentence on both platforms. An engine on the application's data source joins the
caller's transaction, so the entry is written in it. On Spring Boot such an engine is built with the
application's own transaction manager, and its commands run in the application's transaction. An
engine which runs on a data source of its own, given with
`vanillabp.adapters.<id>.data-source-name`, does not join the caller's transaction. So the entry
gets a transaction of its own.

That is the honest answer rather than a correct one. The entry and the engine's work then commit
separately, and a crash between the two can leave the cockpit told about something the engine
rolled back, or the other way round. The engine's own transaction is the only place that could be
fixed, and an engine which does not share the application's data source has no such place. An
application which wants the two committed together puts the engine on the application's data
source, and then the answer is `true` on either platform.

On Quarkus the engine runs on the engine's JTA configuration with the container's transaction
manager, so every command is enlisted in the transaction of whoever called it. That says nothing
about atomicity. A JTA transaction around two data sources which are not XA is still two commits,
so an entry written there would only look like part of the engine's transaction. Configuring both
data sources as XA is not asked for. The answer is the one above, on Quarkus as on Spring Boot.

The extension does not read the data source key to answer this. A named data source decides which
database the engine writes to, and it is the adapter which knows what that means for transactions.

## 6. Which transaction the entry is written in is answered by the platform, not by a property - the Quarkus answer superseded by decision 9

*Merged into decision 5 on 2026-10-12, before the 1.0 release.* Decision 5 now says that the Camunda
7 adapter answers whether the entry joins the engine's transaction, and what it costs where it does
not.

## 7. An engine writing none of the process history the cockpit reads ends the boot

The cockpit learns that a workflow started, ended or was cancelled from what the engine writes about
the process instance (decision 3). At history level `none` the engine writes none of it, and an
application configured that way would run with a cockpit which shows no case and says nothing about
why. Camunda writes the process-instance events from history level `activity` upwards. So
`activity` is the lowest level an application can run this extension on, and `none` is the only one
of Camunda's own levels which leaves the cockpit with nothing.

The task history is not needed. A report is built while the listener runs (decision 10). So the
cockpit never reads a historic task instance, and it does not read the candidates of a task from the
identity-link log either. An engine which writes no task history runs the cockpit fine. What `audit`
and `full` add on top is variable, form-property and identity-link history, and the cockpit reads
none of it.

The check asks the level instead of comparing its name against a list. A history level is an object
an application may bring along itself through `setCustomHistoryLevels`, and it answers per event
type. Asked with no entity it says whether it writes events of that type at all, which is exactly
what is being asked here. A list of names would judge a level nobody but the application knows, and
it would wave through a level called `activity` which somebody replaced with one writing less.

Where an event the cockpit reads is missing, the boot ends. The message names the engine's level,
the events it does not write, the lowest level which writes them, and the fact that the engine's own
default already does. An application which never touched the level will therefore never see it.

The extension asks through an engine plugin of its own rather than while it customizes the
configuration. The customizers run before the plugins of the application, which is where a level is
set, and `auto` names no level at all until the engine has read the one its database was created
with. The level is not a key of this extension and not one of the Camunda 7 adapter either. An
application which sets it does so through an engine plugin or a customizer of its own.

## 8. An engine writing none of the history the cockpit reads ends the boot

*Merged into decision 7 on 2026-10-12, before the 1.0 release.* Decision 7 now says which history
the cockpit reads, and that an engine which writes none of it ends the boot.

## 9. The adapter answers whether the entry joins the engine's transaction, and it answers the same on both platforms

*Merged into decision 5 on 2026-10-12, before the 1.0 release.* Decision 5 now says that the
adapter's answer is the same on Spring Boot and on Quarkus, and why the old Quarkus answer was
dropped.

## 10. The report is built at the event, out of what the engine handed over

The Business Cockpit used to build a report when the outbox entry was dispatched. It builds it at
the moment of the event now, and the report travels with the entry. That is the cockpit's own
decision, written down in `business-cockpit`. What follows here is what it means for a Camunda 7
engine.

A report is built inside the engine command which fired the event. The command has not been
flushed yet. So the history of this very event is not in the database, and a query for it answers
nothing at all. A workflow which was just started is not in the historic process instances, and a
task which is being completed answers no variables any more. So the old reading through the
engine's query API cannot stay where a report is built.

It does not have to. Everything a report needs is in what the engine handed over. A task listener
gets the task, its execution and the process definition that execution runs on. Together they carry
the assignee, the candidates, the due and follow-up dates, the BPMN names, the business key and
every variable the task can see. The handler of a process-instance history event gets the business
key, the process definition with its name and, for a start, who started the case.

The query stays for what the application asks. `BusinessCockpitService.getUserTask` reads a task
somebody names, and `aggregateChanged` says that a case changed. No event is near either of
them, and both are about the state of now. So `Camunda7CockpitBridge` has two ways in. The caller
decides which one runs, not a configuration. While this thread reports an event about that very
task or that very workflow, the answer comes out of the event. Otherwise it comes out of the
engine. `Camunda7EventBeingReported` carries the event from one half to the other.

Three things get better. A completed task reports the variables it saw, and no later reading could
get them back. A report which waits in the outbox, because the cockpit server is down, says what
was true when it happened, not what is true when the server comes back. And a workflow which was
just created is reported at all. Its report used to be built from a historic process instance which
does not exist yet.

The `initiator` of a user task is not filled in at all. Camunda 7 records who started a case in the
history of the process instance and nowhere else. A start event of that instance carries it, and an
end event does not repeat it. An event about a task could only get it with a second query, and this
decision took exactly that query out. This adapter puts nothing there and leaves the field empty.
The cockpit's extension decides what a report finally carries, because the rule lives there. It
demands an initiator and takes the value a details provider of the application set, or the constant
for a module which knows no action a user causes. An adapter which knows nobody writes nobody, and
that is all it does here.

The `initiator` of a case is untouched. It is who started it, and it is reported with the case's
creation. An end reports none, and the cockpit keeps what the creation told it.

Two readings are gone with all this. A task the engine has finished with is not looked up in the
historic task instances any more, and its candidates are not read again from the identity-link log.
The report of its end was built while the task was still there, and a question of the application
is about a task which is running. Nothing else ever read them. So an engine which writes no task
history runs this extension fine, and the boot check of decision 7 asks for the process-instance
events alone.

## 11. Every wait for a report names the case it is about

Decided on 2026-10-03.

No test of this repository waits for the next report on a collecting path any more. A wait on
`/usertask/created` or `/workflow/created` names the business key of the case it is about. Every
report of that case carries that key, and no other report does. Nine waits were on such a path,
and the cockpit server of the test refuses them from now on.

Why:

Every test of a module reports into one server, and the dispatch of an outbox entry outlives the
test which caused it. So a report of an earlier test can arrive on a collecting path at any moment.
A wait which takes the next report of its kind then accepts that report. The test then walks
on although nothing it provoked has happened yet. Four of these nine had a `forgetRequests()`
behind them, three of them on the very next line, and that forget threw away the report the test
had really been waiting for.

The find came out of the Process-Engine-API adapter, where eight waits had the same shape. This
repository was measured afterwards and had nine.

What a wait names here:

`Camunda7CockpitTest` already had the idiom, as a local named `thisCase`:

```java
"\"businessId\":\"%s\"".formatted(aggregate.getId())
```

It is a method now, `reportsOf(aggregate)`, so the class says it once instead of nine times. The
business key answers for both paths, because the report of a user task carries the key of its case
as well.

`Camunda7TwoAdapterIdsTest` now keeps the started case in a variable, so it can name it. Before, it
started a case and threw the result away.

What stays:

The `forgetRequests()` calls stay where they are. A test which provokes two reports about the same
case tells them apart by waiting for the first, forgetting it and waiting again, and the
identifier alone cannot do that. Only the wait in front of such a forget was wrong.

The other `awaitAnyRequest` calls stay as they are. They wait on `/usertask/<id>/completed`,
`/workflow/<id>/cancelled` and the like, and only the case under test can report there.

Where this is referred to, each in its own words rather than by number:

- `spring-boot/.../Camunda7CockpitTest.java`: 8 waits and the `reportsOf` method
- `spring-boot/.../Camunda7TwoAdapterIdsTest.java`: 1 wait
- the decision log of `business-cockpit`: why the cockpit server refuses the wait instead
  of trusting the next test class to get it right

## 12. A workflow which gets its first name is reported as created, with the moment it started

Decided on 2026-10-04 for story 1440. Before, such a workflow reached the cockpit as an update.

Related entries: 3 (a workflow's lifecycle is read from the engine's history) and 10 (the report is
built at the event). This entry adds to 3 and changes neither of them.

A timer, a signal or a message correlated past VanillaBP starts a process instance without a
business key. The engine writes the start into its history at once, and the history event carries
no business key. The extension has no workflow aggregate to report it for, so it skips it.

The Camunda 7 adapter then asks the application to build the aggregate, in the listener of the
start event, and writes the aggregate's id into the business key. The engine writes that as a
change of the process instance. The extension reported it as `UPDATED`, with the clock of that
moment as its time.

`Camunda7BpmsStartedWorkflowTest` measured it on Spring Boot before the change. A signal start
arrived once, as `/workflow/<id>/updated`, 11 milliseconds after the instance started. A start
through `ProcessService` arrived once, as `/workflow/created`, at the moment the instance started.

The cockpit server creates a case from a change it never saw created, which is decision 18 in
`business-cockpit`. So the case was there, but it began at the time of the change.

A start without a business key is remembered, with the moment it started. The next update of that
instance which carries a business key is reported as `CREATED`, at the remembered moment. So the
case arrives once, as created, like a case the application started.

The memory lives as long as the engine command which started the instance. A listener on the
command context drops the entry when the command ends or fails. The name arrives in that same
command, so nothing more is needed. A start which never gets a name is no case of the cockpit. An
update in a later command is a real update and stays `UPDATED`.

Why not the other way, which waits with the start until the command ends? It would report the
start late and still have to keep the update from being reported. That is the same memory, plus a
report which is no longer built at its event, against decision 10.

A modeller can put `camunda:asyncBefore` on a start event. The engine then writes the start in one
transaction, and the listener of the start event runs later in a job. The name arrives in a
different command, after the memory was dropped. Such a workflow still arrives as `UPDATED`, and
the server creates the case at the time of the change, as before. Nothing in VanillaBP sets
`asyncBefore` on a start event, so the case needs a model which asks for it.

## 13. A details provider does not serve a user task, so a task only the cockpit shows is marked as served elsewhere

This entry adds to decision 2.

### What changed around this adapter

The platform now asks for a `@WorkflowTask` method or the line `implemented-externally=true` for
every task of a claimed process. Without either, the start ends. The platform states this rule in the
decision log of `adapter-platform-integration`. Before it, the Camunda 7 adapter let a user task
without a method pass and named it once at INFO, and nothing was refused. The test applications of
this repository relied on that. Their user tasks have a `@UserTaskDetailsProvider` and no method,
and after the platform change none of them started.

### What this adapter does about it

A `@UserTaskDetailsProvider` does not count as serving a task (the maintainer, 2026-10-08). The
provider tells the cockpit what to show about a task. It does not do the work the task stands for,
and the start cannot know that a person works the task off in a task list. So decision 2 stays as it
is: every user task is reported, with or without a provider. But a user task of a claimed process
which has no method needs the line, the same as in any other application.

The test applications write the line at the task, by element id, one line per user task. That is the
narrowest place the key has. A line at the workflow or at the workflow module would also work, but
it would quietly cover a user task added to a test model later. The start would then no longer tell
anybody that the new task has neither a method nor a line. The tests use the element id, not the
form key. One test process has a user task without a form key, and the configuration of a task is
moving to the element id anyway.

No test of this repository checked that an unserved user task passes. The test for a user task
without a form key now marks that task by its element id, and still checks that the cockpit is told
about it. The rule itself is tested in the platform.

The wiki now says this next to its link to decision 2: a provider decides what the cockpit shows,
and the line says that no method of the application serves the task.

## 14. Only a process a `@WorkflowService` claims gets a listener and is reported

This entry adds to decisions 2 and 4.

The platform repository `adapter-platform-integration` sorts the processes a Camunda 7 engine runs
into three kinds:

- A: a `@WorkflowService` of the application claims the process, as its `bpmnProcess` or as one of
  its `secondaryBpmnProcesses`.
- B: the workflow module deploys the process, but no `@WorkflowService` claims it. The platform
  allows this only when the process is marked with
  `vanillabp.workflow-modules.<wm>.workflows.<id>.implemented-externally=true`.
- C: the process is foreign. It is only in the engine, for example deployed through the Camunda API.

The platform rule is that VanillaBP leaves B and C as they were modelled. They get no listener and
no change to the BPMN, and nothing reacts to them. This extension follows the same rule:

- `Camunda7CockpitWiring.wireBpmn` remembers a process only if it is A. The core calls `wireBpmn`
  for B too, so the extension asks itself, through
  `WorkflowTaskWiring.isClaimedByAWorkflowService(workflowModuleId, bpmnProcessId)`. That is the one
  question all three cockpit adapters ask. The extension gets `WorkflowTaskWiring` as a bean on Spring
  Boot and on Quarkus, and it builds no answer of its own out of the election or out of
  `resolveWorkflowAggregateIdName`.
- `Camunda7UserTaskParseListener` attaches the cockpit's listeners only to user tasks of a remembered
  process. It looks the process up by the tenant and the process definition key the engine stores.
  That is the same lookup decision 4 describes for events. So the listener and the report always
  agree on which processes count, also for a process of another workflow module of the same
  application. If the module deploys into a tenant, a foreign process without a tenant does not
  match, even when it has the id of a claimed process.
- `Camunda7CockpitEvents` reports nothing about a process it cannot look up. A process of B or C is
  never remembered, so its tasks and its workflows are never reported, also when the process
  instance carries a business key.

Before this change, every process of the module was remembered and every parsed user task got the
listeners. A process of B which ran with a business key appeared in the cockpit as a case. Its
aggregate id was the business key, but no aggregate existed and no details provider could serve it.
The Camunda 8 cockpit adapter never showed such a process, so the same model gave two answers
depending on the BPMS.

A process a call activity starts is A when a `@WorkflowService` names it as a secondary process. Its
user tasks get the listeners and are reported, as before.

Decision 2 says that every user task is reported. That now means every user task of a process of
kind A. Decision 4 says that a process which is not among the remembered ones is passed over. That
now includes B.

## 15. A called process with a workflow aggregate of its own is a case of its own

*Merged into decision 3 on 2026-10-12, before the 1.0 release.* Decision 3 now says which instances
are a case of their own, and how the case of an instance is found.

## 16. The wiring names the user tasks of a model, so their providers are checked against its version

Built by story 1476 on 2026-10-11, with decision 64 of the Business Cockpit.

The Business Cockpit ends the start where a user task of the deployed model has details providers
but none of them covers the version the engine gave the model. VanillaBP does that check. It knows
the providers, but not the user tasks of a model. So `Camunda7CockpitWiring#wireBpmn` names every
user task of the process to the extension (`BusinessCockpitEventPublisher#userTaskWired`). It
passes the same values the task listener reports later: the form key, or the element id where there
is none, and the element id.

The model the wiring sees may carry the process id with the workflow module in front of it. The
wiring does not know which adapter prepared the model, so it looks for both spellings. A user task
inside a sub-process counts for the process around it.

A user task of a called process is reported with the called process and with the version of its
process definition, not with the caller's. The version of a task provider refers to the model the
task belongs to. `Camunda7CockpitEventsTest` holds both: the user tasks a wiring names, and the
version a task of a called process carries.

## 17. On Quarkus, an engine on a data source of its own needs XA on one side

Decision 5 said that XA is not asked for on Quarkus, and that a JTA transaction around two data
sources which are not XA is still two commits. That is wrong. On Quarkus an engine on a data source
of its own joins the same JTA transaction as the application's data source, and Narayana takes in
only one data source without XA per transaction. The second one fails with "Exception in
association of connection to existing transaction". Then the engine's job rolls back, and a start
through the outbox fails with "Failed to enlist" and is repeated without end. So there are not two
commits. There is no commit at all.

The Camunda 7 adapter now checks this at boot and stops with a message which names both data
sources and the key to set. One XA side is enough: either the engine's data source or the
application's data source sets `jdbc.transactions: xa`. The extension does not check anything of
its own, because the adapter's check runs first and covers the case.

The rest of decision 5 stays. XA is what lets the engine's job and the application's work share one
transaction at all. It does not change the adapter's answer: an engine on a data source of its own
does not join the application's transaction, on Quarkus as on Spring Boot, so the cockpit's entry
still gets a transaction of its own.

`Camunda7OwnDataSourceTest` runs the engine on an XA data source.

## 18. A suspension is told apart from other updates by the state the instance had before, and it is reported for every open task and for the case

This decision narrows one sentence of decision 3: "Anything else about the instance becomes an
update." An update which suspends or activates a process instance becomes a suspension or an
activation instead.

The cockpit shows a suspended task and a suspended case. Only the reports
of a suspension and an activation change that, so a report this adapter misses is never healed by a
later one.

### What the engine does

Suspending or activating a process instance switches its executions and its tasks with bulk SQL
updates. No task listener runs. Then the command writes one history event `PROCESS_INSTANCE_UPDATE`
per instance, and the extension's history handler receives it. The same command runs for a process
definition with `includeProcessInstances(true)`, for a definition suspended at a later moment (from
a timer job), and for a batch, synchronous or asynchronous. A definition suspended without its
instances changes no instance and writes no event, so nothing is reported, which is right.

### How a suspension is recognized

Every update of an instance carries its state, also one which only gave it a business key or moved
it to another version of its process. So the state alone does not say that the suspension changed.

The engine runs a bulk update when the command ends. Up to then the instance the command holds still
has its old state. That is why the suspension command writes the new state into the history event
itself, and every other update takes the state from the instance. So the handler compares the state
of the event with the state of the instance the command holds. Where they differ, the suspension
changed. Where they are the same, the event is an ordinary update.

The class of the running command was the other candidate. It does not work for the timer and the
asynchronous batch: both run the suspension command inside the command of the job, so the running
command is the job's.

The comparison also leaves out an instance whose state stays. A definition suspended with its
instances updates every instance, also one somebody suspended before. That one is not reported
again, so it keeps the moment and the person of its own suspension.

### What is reported

- Every open user task of the instance: `SUSPENDED` or `ACTIVATED`, through
  `publishUserTaskSuspension`. The task is found by its process instance id, so the tasks of a
  called instance are not reported. The engine does not suspend a called instance together with its
  caller. A task is reported only where the extension's own task listener sits on its element. The
  listener knows the identifiers the task is reported with everywhere else.
- The workflow, where the instance is a case of its own (decision 3): `SUSPENDED` or `ACTIVATED`,
  through `publishWorkflowSuspension`. A step of its caller's case reports its tasks and no
  workflow, because the case is not suspended.
- No update. Before this decision a suspension reached the cockpit as an update of the workflow.
  The update asked the details provider about data nobody changed.

Each report is written into the engine's transaction like every other report. It reaches the
cockpit if and only if the suspension was committed.

The person is the user signed in on the thread which runs the command:
`CommandContext.getAuthenticatedUserId()`. It goes out as the initiator of the report, and the
cockpit stores it as `suspendedBy`. Nobody is signed in in a REST call without authentication, so
that report carries no person.

Nobody is signed in in the job executor either. An asynchronous batch runs there, but the engine
keeps the user who created the batch (`BatchEntity.getCreateUserId()`), and that user asked for the
suspension. So where nobody is signed in and the running job is a job of a suspension batch, the
report names the creator of the batch. The batch is found through the job: its job definition has
the type of the suspension batch, and the configuration of that job definition is the id of the
batch. The Camunda 8 adapter names the same person, because the audit log of Camunda 8 records the
creator of a batch operation as the actor of each instance. A timer which suspends a process
definition at a later moment keeps no user, so its report carries no person.

The user operation log is no better source: it needs the history level `full`, and by default it is
written only for a signed-in user anyway.

The moment is the engine's clock (`ClockUtil`) when the handler runs. The engine stores no moment
of a suspension. The engine has no id of its own for a suspension either, so the event id names the
task or the workflow, the kind and that moment.

The prefilled details stay without `suspendedAt` and `suspendedBy`. The engine knows only whether
an instance is suspended, not since when or by whom.

## 19. A snapshot carries no sources jar and no javadoc jar, and a request Central refuses with 429 or 503 is repeated

Maven Central sits behind Cloudflare. It answered the GitHub runners with 429 Too Many Requests,
and a publish of a snapshot failed in the middle. Every file a publish uploads is one more request,
so a snapshot now uploads fewer files, and a refused request is repeated instead of failing the
build. The Business Cockpit made the same change, see decision 85 in the DECISIONS.md of
`business-cockpit`.

A snapshot carries the jar, the POM and their checksums, and nothing else. The root POM no longer
binds `maven-source-plugin`. It did so before, so that a snapshot showed sources in the IDE. Nobody
builds against the classes of this adapter. An application adds the dependency and lets Spring
Boot or Quarkus wire it, so a sources jar and a javadoc jar of a snapshot help nobody. This
repository never bound a javadoc jar outside a release.

A release still carries a sources jar and a javadoc jar for every module it publishes. The profile
`release` of `io.vanillabp:release-parent` binds both, together with the signature.

The javadoc check stays in every build. It is the execution `check-javadoc` of the parent, and it
does not depend on the jar. With `failOnWarnings` of the root POM, a javadoc error or warning still
fails the pull request, and not only the release.

Every module is published as before.

`.mvn/maven.config` tells the HTTP transport of Maven Resolver 1.9, the one in Maven 3.9, how to
repeat a request which a server answers with 429 or 503:

|                        property                         |   value   |                             what it means                             |
|---------------------------------------------------------|-----------|-----------------------------------------------------------------------|
| `aether.connector.http.retryHandler.count`              | `2`       | how often one request is repeated                                     |
| `aether.connector.http.retryHandler.interval`           | `15000`   | the pause before repeat n is n times this, in milliseconds            |
| `aether.connector.http.retryHandler.intervalMax`        | `2100000` | a longer pause, also one asked for by `Retry-After`, ends the repeats |
| `aether.connector.http.retryHandler.serviceUnavailable` | `429,503` | the answers which are repeated                                        |
| `aether.connector.basic.parallelPut`                    | `false`   | one upload after the other, not five at once                          |

Maven Central answers a GitHub runner with 429 and a `Retry-After` of about half an hour. Its
limit counts the requests of the runner's address, which other users share, and a request during
the block makes the block longer. So the resolver waits as long as the header asks, up to 35
minutes, and repeats a request at most twice. A publish which runs into the block takes half an
hour longer instead of failing. Without the header, the pause before repeat n is n times 15
seconds. Without the file, the resolver repeats three times within 30 seconds. The file
applies to every build, on a laptop and in a pull request as well, and that is meant.

A developer who opens a class of a snapshot in the IDE sees decompiled code. A released version
has sources and javadoc.

## 20. Only a deletion hands its delete reason to the cockpit, and a run the engine tore down is cancelled

### What the extension does

A workflow is cancelled where its process instance ended without a token reaching an end event. The
engine writes that into the state of the history event of the end: `COMPLETED` for a run which reached
an end event, `EXTERNALLY_TERMINATED` or `INTERNALLY_TERMINATED` for a run it tore down. Which of the
two depends on a flag the caller may pass, and the Java API passes `false` by default. So both count.
A deletion without a reason is cancelled as well. Up to now only a deletion with a reason was, because
the engine writes no delete reason where nobody gave one.

The delete reason becomes the comment of the workflow and of its user tasks only where the end is a
deletion: while the engine runs a command which deletes process instances, or a job of a batch which
deletes them. The Camunda web application and the REST API use the same command. A details provider
which sets a comment of its own replaces it.

### Why the running command decides for a user task

The engine deletes the tasks of a process instance first and marks the instance as deleted only
afterwards. So while the task listener runs, the instance looks the same as for a task a boundary event
takes away. The command the engine runs is the only thing which tells a deletion apart. It is the same
for a nested call and for a call of the REST API. A batch runs the command inside its own job, so the
job is what is asked for there.

The engine gives a task the word `deleted` where the person gave no reason. That word is the engine's
stand-in for "none" and is no comment.

### What is no deletion

A boundary event, an interrupting event subprocess and a terminate end event end the run on an end
event of the model. The workflow is completed and nothing gets a comment. A process instance
modification which cancels the last activity tears the run down, so the workflow is cancelled, but it
is no deletion and gets no comment. The same holds for a called process with a workflow aggregate of
its own, which the engine tears down because a boundary event interrupts the call activity of its
caller.

## 21. The extension depends on the extension SPI and no longer on the adapter SPI

`adapter-platform-integration` and `business-cockpit` made the same change on their side, see
decision 120 in the DECISIONS.md of `business-cockpit`. No entry of this log is superseded. Decision
3 and decision 14 still name `WorkflowTaskWiring`, and both are still true: the bean is the same, and
the extension now reads it through `WorkflowTaskClaims`, which `WorkflowTaskWiring` extends.

The extension used to read four types from the core of VanillaBP and the adapter SPI:
`MigrationAdapterProperties` for the configured adapter ids, `NameClashAvoidanceSupport` for how an
engine spells a process id, `MultiInstanceValue` for one iteration of a multi-instance element, and
`WorkflowTaskWiring` for two questions about what the application declared. None of them was a
promise to an extension.

The platform now offers what an extension needs in its SPI artifacts, and the extension uses that:

- `VanillaBpSettings` of the extension SPI answers `adapterIdsOfType`. The Quarkus producer takes it,
  and the Spring Boot auto-configuration waits for a bean of that type.
- `IdentifierScoping` of the integration SPI answers `SEPARATOR` and the static `scopedProcessId`.
  `Camunda7Scope` and `Camunda7CockpitCustomizer` take it.
- `MultiInstanceIteration` of the integration SPI is what `Camunda7CockpitBridge` reads from the
  map of `Camunda7MultiInstances.of`.
- `WorkflowTaskClaims` of the integration SPI answers `isClaimedByAWorkflowService` and
  `workflowsShareTheWorkflowAggregate`, the question decision 3 asks the core.
  `Camunda7CockpitWiring` and `Camunda7WorkflowProcesses` take it, and the two platform modules
  hand it over.

The POMs follow. `migration-adapter` is a test dependency of the core module only. The core module
no longer declares `vanillabp-adapter-spi`. It still arrives through the Camunda 7 adapter. The
Spring Boot module declares
`vanillabp-spring-boot-integration` for `AdapterBeanRegistrarSupport#forEachConfiguredAdapterId`,
which the platform allows: it is asked while beans are registered, before `VanillaBpSettings` is a
bean.

An enforcer rule `an-extension-depends-on-the-extension-spi-alone` in the root `pom.xml` bans
`migration-adapter`, `vanillabp-adapter-spi`, `vanillabp-spring-boot-integration` and
`vanillabp-quarkus-integration` in the scopes `compile`, `provided` and `runtime`. It is the rule of
`extensions-commons`, with one difference: it checks only what a module declares
(`searchTransitive=false`). The Camunda 7 adapter is a BPMS adapter. Its core module depends on the
adapter SPI, and its platform modules depend on the platform integrations, on purpose. A transitive
ban would ban the adapter this extension plugs into, and excluding those artifacts would break the
adapter at runtime. The Spring Boot module takes its platform integration out of the ban, with
`combine.self="override"`, and the comment at the dependency says why.

Referred to by: the root `pom.xml` (the enforcer rule), `spring-boot/pom.xml`, `AGENTS.md` (section
"This is an extension, not a BPMS adapter").

## 22. A version which a platform BOM manages gets no pin here, and each platform module takes its own BOM

Spring Boot and Quarkus each publish a BOM (bill of materials) with the versions of the libraries
they bring. That BOM answers a question nobody here should have to ask: does this version of a
library fit the Spring Boot or Quarkus version in use? The platform has already answered it.

**What a platform manages gets no version of ours.** A library which the Spring Boot BOM or the
Quarkus BOM manages, or which a Spring Boot starter or a Quarkus extension brings along, gets no
version property and no pin in this repository. Renovate raises the BOM, and the library moves with
it.

**Each platform has its own versions.** A Spring Boot module imports the Spring Boot BOM. A Quarkus
module imports the Quarkus BOM. No module imports both. Where both are imported, the first import
wins for every library the two have in common, and the other platform gets a version it was not
built for. This happened with H2: the Spring Boot BOM was imported first, so the Quarkus half got H2
2.4, but Quarkus 3.40.2 needs 2.5.

**A pin of our own is an exception, and its comment says why and when it goes.** There are three
reasons for such a pin. Neither BOM manages the library. A security fix is needed before the BOM has
it. Or a BOM brings a broken version. The comment stands right at the pin. It gives the reason and
says what has to happen before the pin can go, for example "until Spring Boot manages Nimbus" or
"until the Quarkus BOM has 2.5.252 or later". Whoever takes a framework update (Spring Boot,
Quarkus, the BOM of the BPMS) reads these comments, and removes in that same update every pin whose
condition is now met.

**When the two platforms want different versions.** Quarkus may already want a newer version of a
library while Spring Boot still wants the older one, or the other way round. An application runs on
one platform only, so at run time the BOM of its platform wins. The platform modules build and test
with the version of their own platform. A shared module holds code which both halves use (`core`
here). It sets no version of its own, compiles against the older of the two versions, and uses only
API which both versions have. The tests of each platform module prove that the shared code works
with the version of that platform. If the two APIs drift apart, the part which differs moves out of
the shared module into the two platform modules.

**A pin without such a comment is not one of the platform's.** It names a library which neither
BOM brings. It is still checked at every framework update, because a BOM may have taken the
library on since.

POMs written before this entry may still pin what a BOM manages. They are cleaned up in a change of
their own. A new pin follows this entry from now on.
