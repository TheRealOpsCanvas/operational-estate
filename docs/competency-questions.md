# Competency questions

The questions practitioners ask of a software estate, and for each one: what the estate hands a
model, the last mile the model does, and what makes the answer the same for everyone who asks.
Each question will gain a SPARQL query that runs over the worked estates (see the
[roadmap](roadmap.md)).

## What a competency question is

The estate does not answer questions. It points a model at the answer, so that two people asking
the same thing about the same estate get the same answer without either rebuilding the operating
context from scratch. The test is therefore not "does a query return it" but "does the estate
return the same pointers to everyone, and is what remains one bounded step no model can get
wrong". A question is written in five parts:

- **Start with.** What the asker already has: the class, and which one of it.
- **Walk.** The relations followed from there, in numbered steps, each written the way the relation
  runs whichever way it is followed. Relations in one step are followed together.
- **Estate returns.** The pointers: entities on stable keys, edges with their evidence, identifiers
  a tool knows a thing by, paths pinned to a commit.
- **Last mile.** What the model does with them: nothing, one read of a cited file at a pinned
  commit, or one query to a tool by a pinned identifier.
- **Same for everyone.** Why two readers get one answer: what is pinned, what is never
  interpreted on the estate's behalf.

An empty answer says whether it means none or not known, and names what was not read (specification,
section 8). A question whose last mile is a search fails, because a search is where two people get
two answers.

Nine rules the questions are written against:

- **Connections, not interpretations.** The estate holds what a model cannot rebuild per
  prompt, with evidence citing where it was read, and never a reading of a file the model can
  open once pointed at it. A value copied verbatim at a pinned commit is not a reading.
- **The join, not the value.** For anything live, which tool, which identifier, as of when.
- **Every pointer is pinned.** A path at a commit, a field, a tool identifier. Never "the
  current file".
- **Identity is what evidence asserts.** Keys carry what the manifest or repository asserts;
  Application is attached by edges resolved by name. An Environment is never keyed by where it runs,
  and a Deployed Instance is, by the target its deployment writes.
- **One Instance for each place.** `checkout` in prod on two clusters is two Deployed Instances. A
  question about `checkout` in prod starts from each of them, and gives each its own answer.
- **Not known yet is a question to ask.** An Instance runs on a real resource, never on a block of
  code. Where nobody has reported or confirmed that resource, the answer gives the Instance's
  `deployTarget` and says that what it names is not known yet, so a practitioner can be asked for
  it.
- **What a resource is for is resolved one way.** It is the resource's own `provisionedFor`; where
  it has none, that of the State it is `madeBy`; where that has none, the `declaredFor` of the
  Declared Resource it is `declaredAs`, where that names one thing. Where none does, it is not
  known, and the answer says so (specification, section 5, What a resource is for).
- **Up to the code, or down from it, never both.** A question about a deployed thing uses its own
  facts, then its declaration's, reported as read from the code. It never reaches what else the same
  declaration made, such as dev's copy of prod's database. A question about code covers everything
  made from it (specification, section 5, Declaration and deployment).
- **Nothing about a person.** Facts are attributed to the agent that asserted them, ownership
  is by Team, and "who" lives in the CI system or the identity provider, outside the estate.

Every question is stated against the graph alone. Each lists the terms it uses; `(tool)` marks the
live half that belongs to a tool or git.

## Topology and ownership

### Which code repositories deploy which application environments?

Terms: Environment, `deployedInto`, `deployedFrom`; Pipeline, `deploys`, `applies`, `declaredIn`;
State, `provisionedFor`, `appliedFrom`; Declared Resource, `declaredFor`, `partOf`; Component,
`implementedIn`, Repository.

- **Start with.** Environment: every one.
- **Walk.**
  1. Deployed Instance `deployedInto` Environment; State `provisionedFor` Environment; Declared
     Resource `declaredFor` Environment
  2. State `provisionedFor` Deployed Instance; State `appliedFrom` Component; Declared Resource
     `partOf` Component
  3. Deployed Instance `deployedFrom` Repository; Component `implementedIn` Repository
  4. Pipeline `deploys` Deployed Instance; Deployed Instance `deploys` Deployed Instance; Pipeline
     `applies` State, Component; Deployed Instance `applies` State, Component
  5. Pipeline `declaredIn` Repository
- **Estate returns.** For every Environment, each Instance `deployedInto` it with the Repositories
  it is `deployedFrom`, and each State `provisionedFor` it and block `declaredFor` it with the
  Repository its code is in; for each, the Pipeline and job, or the deployment controller, that
  `deploys` or `applies` it, with the Repository a Pipeline is `declaredIn`. The Repositories of an
  Environment are these, each once.
- **Last mile.** None.
- **Same for everyone.** Committed facts on stable keys with the citation that established each. An
  Environment with nothing deployed into it and nothing for it has no Repository, and the answer
  says so.

### What deploys `user-svc` into prod?

Terms: Environment, `deployedInto`, `deployTarget`, Pipeline, Deployed Instance, `deploys`.

- **Start with.** Deployed Instance: `user-svc` in prod, one for each cluster it is deployed to.
- **Walk.**
  1. Deployed Instance `deployedInto` Environment
  2. Pipeline `deploys` Deployed Instance; Deployed Instance `deploys` Deployed Instance
- **Estate returns.** For each cluster, by its `deployTarget`, the `deploys` edges into the Instance
  there, from the Pipeline and job that deploy it or from the deployment controller, itself a
  Deployed Instance, that rolls it out; the job's rule, cited.
- **Last mile.** Nothing more to learn what deploys it. Whether the deploy waits for an approval or
  a branch is one read of the cited rule.
- **Same for everyone.** The job and its citation are pinned; nobody interprets the rule on the
  estate's behalf.

### What happens when I merge to `main` in this repository?

Terms: Repository, `declaredIn`, Pipeline, `triggers`, `deploys`, `applies`; one file read (tool).

- **Start with.** Repository: the one merged into.
- **Walk.**
  1. Pipeline `declaredIn` Repository
  2. Pipeline `triggers` Pipeline
  3. Pipeline `deploys` Deployed Instance; Pipeline `applies` State, Component
- **Estate returns.** From the Repository: each Pipeline `declaredIn` it, with each `triggers` edge
  with the variables it sends and the target Pipeline's key. From the target Pipeline: its `deploys`
  and `applies` edges per job and their targets.
- **Last mile.** Two steps on stable keys, then one read of the cited rule where the question
  turns on a gate.
- **Same for everyone.** A chain of connections on keys the model can re-resolve, rather than a
  computed verdict true at one reading of files nothing re-checks. An effective gate or a
  deployment path is deliberately not computed.

### What is this cloud resource for?

Terms: Deployed Resource, `madeBy`, State, `provisionedFor`, `declaredFor`, `appliedFrom`; Declared
Resource, `declaredAs`, `partOf`; `instantiatedFrom`; `deployedInto`.

- **Start with.** Deployed Resource or Declared Resource: the cloud resource, by its provider id, or
  the block of code that declares it.
- **Walk.**
  1. Deployed Resource `madeBy` State; Deployed Resource `declaredAs` Declared Resource; Declared
     Resource `partOf` Component
  2. State `provisionedFor` Application, Environment, Core Infrastructure, Deployed Instance;
     Deployed Resource `provisionedFor` Application, Environment, Core Infrastructure, Deployed
     Instance; Declared Resource `declaredFor` Application, Environment, Core Infrastructure; State
     `appliedFrom` Component
  3. Deployed Instance `instantiatedFrom` Component; Deployed Instance `deployedInto` Environment,
     Core Infrastructure
- **Estate returns.** The one Instance, Environment, Application, or Core Infrastructure the
  resource is for, and whether that is stated on it, on the State it is `madeBy`, or on its
  declaration; from an Instance, the Components it is `instantiatedFrom` and its Scope. Asked of a
  Declared Resource, what it is `declaredFor`, which may be several Environments, the Component it
  is `partOf`, and each Deployed Resource `declaredAs` it with the same.
- **Last mile.** None.
- **Same for everyone.** What it is for is resolved one way and never matched by name. A load
  balancer a Kubernetes manifest caused, which no State lists, says for itself what it serves. Where
  nothing says it, the answer is that it is not known.

### What team is accountable for this application, or for what it runs?

Terms: Team, `ownedBy`, State, `madeBy`, `provisionedFor`, `deployedInto`, `placedUnder`.

- **Start with.** Application or Core Infrastructure or Repository or Cloud Account or Deployed
  Instance or Deployed Resource: the application, or anything it runs or is made of.
- **Walk.**
  1. Deployed Resource `madeBy` State
  2. State `provisionedFor` Application, Environment, Core Infrastructure, Deployed Instance;
     Deployed Resource `provisionedFor` Application, Environment, Core Infrastructure, Deployed
     Instance
  3. Deployed Instance `deployedInto` Environment, Core Infrastructure
  4. Environment `placedUnder` Application
  5. Application `ownedBy` Team; Core Infrastructure `ownedBy` Team; Repository `ownedBy` Team;
     Cloud Account `ownedBy` Team
- **Estate returns.** For an Application, a Core Infrastructure, a Repository, or a Cloud Account,
  the Team it is stated to be `ownedBy`, with the catalog that names it or the agent that confirmed
  it. For a Deployed Instance, the owner of its Environment's Application, or of its Core
  Infrastructure. For a Deployed Resource, the owner of what it is for.
- **Last mile.** None.
- **Same for everyone.** A Team carries no personal data; who is on it is outside the estate. Where
  nothing states an owner, the answer is that no owner is recorded. Who owns the code is a separate
  question, asked of the Component.

### What team owns this Component?

Terms: Component, `componentPath`, `implementedIn`, Repository, Team, `ownedBy`; the code owners
file (tool).

- **Start with.** Component: the one asked about.
- **Walk.**
  1. Component `implementedIn` Repository
  2. Component `ownedBy` Team; Repository `ownedBy` Team
- **Estate returns.** The Component's path and its Repository, whose code owners file is in a known
  place; the owner stated on the Component; the owner stated on the Repository. The answer is the
  first of these that names a Team: the code owners rule matching the Component's path, the
  Component's stated owner, the Repository's stated owner. Otherwise no owner is recorded.
- **Last mile.** One read of the code owners file, for the rule that matches the path.
- **Same for everyone.** The order is fixed. The answer says where the owner came from: a rule for
  that Component's path, a default, or a practitioner's confirmation. The Repository's owner, and a
  rule that matches every path, are defaults, reported as worth confirming and never as an owner
  stated for that Component. A rule that names only individuals gives no owner, and a missing one is
  never filled from commit history or a name. The Team accountable for what runs is a separate
  answer.

### Which Environments are production, and what runs in them?

Terms: Environment, `environmentTier`, `deployedInto`, State, `madeBy`, `provisionedFor`, `runsOn`,
Core Infrastructure.

- **Start with.** Environment: every one confirmed as production.
- **Walk.**
  1. Deployed Instance `deployedInto` Environment; State `provisionedFor` Environment; Deployed
     Resource `provisionedFor` Environment
  2. Deployed Instance `runsOn` Deployed Resource; Deployed Resource `madeBy` State
  3. State `provisionedFor` Core Infrastructure; Deployed Resource `provisionedFor` Core
     Infrastructure
- **Estate returns.** Every Environment whose confirmed `environmentTier` is `production`, with the
  agent that confirmed it; each one's Deployed Instances, the resources provisioned for it,
  themselves or through their State, and the resources its Instances run on; each Core
  Infrastructure whose resources those Instances run on, reported as serving production; and, apart
  from them, the Environments with no confirmed tier.
- **Last mile.** None.
- **Same for everyone.** The tier is confirmed once and attributed, never read from a name, so an
  Environment called `live` and one called `prod` answer the same way for every reader. A Core
  Infrastructure has no tier, and its target name is never taken as proof. One with no confirmed
  tier is reported as unconfirmed, never as not production.

### What infrastructure is declared for prod?

Terms: Environment, Declared Resource, `provisionedFor`, `declaredFor`, `partOf`, Component, State,
`appliedFrom`, `requires`, `implementedIn`; Deployed Resource, `madeBy`, `declaredAs`;
`deployedInto`.

- **Start with.** Environment: prod.
- **Walk.**
  1. Deployed Instance `deployedInto` Environment
  2. State `provisionedFor` Environment, Deployed Instance; Declared Resource `declaredFor`
     Environment; Deployed Resource `provisionedFor` Environment, Deployed Instance
  3. State `appliedFrom` Component; Component `requires` Component
  4. Declared Resource `partOf` Component; Component `implementedIn` Repository
  5. Deployed Resource `madeBy` State; Deployed Resource `declaredAs` Declared Resource
- **Estate returns.** The Declared Resources `declaredFor` prod, such as
  a load balancer in Kubernetes manifests, and those in the Components prod's States were
  `appliedFrom`, with the modules those `requires`; each with its Component, Repository, and line;
  and beside each, the Deployed Resources for prod that are `declaredAs` it, or that none is known.
- **Last mile.** None. Whether a condition in the code leaves a block out for prod is one read of
  the cited declaration.
- **Same for everyone.** It is answered before anything is deployed, from cited code. A block with
  nothing deployed for prod is reported as not known to be deployed, never as missing. A block that
  is also for dev is on both lists, and dev's copy of it is never listed as prod's.

### What does each repository hold: software, infrastructure as code, or CI/CD definitions?

Terms: Repository, Component, `implementedIn`, `sourceKind`, Pipeline, `declaredIn`; the sources a
scan read.

- **Start with.** Repository: every one.
- **Walk.**
  1. Component `implementedIn` Repository; Pipeline `declaredIn` Repository
- **Estate returns.** Each Repository with the Components `implementedIn` it, by kind, and the
  Pipelines `declaredIn` it. Kind `code` is software, and every other kind is infrastructure as
  code. A Repository that was read and holds none of one is reported as looked and not found; one
  not read, or read in part, as not known.
- **Last mile.** None.
- **Same for everyone.** What a Repository holds is counted from what is recorded in it, and an
  empty count is told apart from one nobody took by what the scan read.

### What does this software's former name refer to after a rename?

Terms: `key`, `name`, `alternateName`, `componentPath`, `placedUnder`, `deployedInto`,
`instantiatedFrom`.

- **Start with.** Application or Component or Environment or Deployed Instance: whichever carries
  the former name as a current or alternate name.
- **Walk.**
  1. Environment `placedUnder` Application; Deployed Instance `deployedInto` Environment; Deployed
     Instance `instantiatedFrom` Component
- **Estate returns.** The established entity with its current and alternate names, its unchanged
  key, and its existing relationships and dependents.
- **Last mile.** None. Multiple matches are reported with their identity scopes, not merged by name.
- **Same for everyone.** Renames and imports retain established keys and former names. A reader
  follows the same references before and after the rename, regardless of local identifiers.

### Where is the state of this Component kept, and has it been read?

Terms: Component, `appliedFrom`, State, `recordAddress`, `recordedIn`, Record, `recordLocation`,
Deployed Resource, `madeBy`, `declaredAs`; `partOf`, `requires`, `applies`, `provisionedFor`.

- **Start with.** Component or Declared Resource: a root, a module, or a block of code in one. A
  chart and Kubernetes manifests leave no State, and the answer for one says so. The next question
  asks the reverse, of the place that keeps state.
- **Walk.**
  1. Declared Resource `partOf` Component; Component `requires` Component
  2. State `appliedFrom` Component; Pipeline `applies` State, Component
  3. State `recordedIn` Deployed Resource, External System, Cloud Account; State `provisionedFor`
     Application, Environment, Core Infrastructure, Deployed Instance
  4. Deployed Resource `madeBy` State; Deployed Resource `declaredAs` Declared Resource
- **Estate returns.** Each State the Component was applied as, with what it is `provisionedFor`;
  where its record is kept: its `recordAddress`, the bucket, service, or Cloud Account it is
  `recordedIn`, and the location in it as written, each cited to the lines that set it; whether a
  scan read the record, and as of when; and the Deployed Resources it lists. A State with no
  `recordedIn` is reported as kept somewhere the estate does not hold. For infrastructure code with
  no State, the answer is that no State was found, with each Pipeline job that `applies` the
  Component. A module is never applied by itself, so for a module the answer is the States and the
  Pipeline jobs of the roots that `requires` it, directly or through others, never that no State was
  found.
- **Last mile.** Nothing more to learn where it is kept. To see what is in it, read the record at
  that location, with a credential that can reach it.
- **Same for everyone.** The location is read from cited files and never guessed. Until the record
  is read, what the State made is "not read", never nothing, and infrastructure code with no State
  is "no State found", never "not applied".

### Which States are kept in this bucket or service?

Terms: State, `recordedIn`, `recordLocation`, `provisionedFor`, `ownedBy`, `appliedFrom`;
`deployedInto`, `placedUnder`.

- **Start with.** Deployed Resource or External System: the place that keeps state: a bucket of
  state files or a hosted state service.
- **Walk.**
  1. State `recordedIn` Deployed Resource, External System
  2. State `appliedFrom` Component; State `provisionedFor` Application, Environment, Core
     Infrastructure, Deployed Instance
  3. Deployed Instance `deployedInto` Environment, Core Infrastructure; Environment `placedUnder`
     Application
  4. Application `ownedBy` Team; Core Infrastructure `ownedBy` Team
- **Estate returns.** Every State `recordedIn` it, each with the location of its record there, such
  as a state file's path; the Component it was `appliedFrom`, where one is known; what it is
  `provisionedFor`, and that one's owner, or that neither is known. Listed apart, because any of
  them could be kept there too: the States whose place is not known, and the infrastructure code
  with no State found.
- **Last mile.** Nothing more for the States the estate knows. To find state files it does not know,
  list what is in the bucket or service and compare.
- **Same for everyone.** The answer comes from the places cited files name, so everyone gets the
  same list whether or not they can open the bucket. It says how many States have no known place, so
  an empty list is not read as an empty bucket.

### Why is this different in dev and prod?

Terms: Component, `instantiatedFrom`, Deployed Instance, `deployedInto`, `deploys`, `deployedFrom`
and its Declared Version; `appliedFrom`, State, `provisionedFor`, `applies`, `job`; file reads
(tool).

- **Start with.** Component: the software or the infrastructure code that behaves differently in the
  two.
- **Walk.**
  1. Deployed Instance `instantiatedFrom` Component; State `appliedFrom` Component; Pipeline
     `applies` Component
  2. Deployed Instance `deployedInto` Environment, Core Infrastructure; State `provisionedFor`
     Application, Environment, Core Infrastructure, Deployed Instance
  3. Pipeline `deploys` Deployed Instance; Deployed Instance `deploys` Deployed Instance; Pipeline
     `applies` State; Deployed Instance `applies` State
  4. Deployed Instance `deployedFrom` Repository
- **Estate returns.** For software, its Instance in each Environment and on each cluster, with its
  declared version and the job or the deployment controller that `deploys` it. For infrastructure
  code, its State for each, with the job or controller that `applies` it. Each job comes with the
  variables it sets and its definition, pinned to a commit.
- **Last mile.** Read the two jobs, or the controller's configuration for the two, and the settings
  files they name, and compare them.
- **Same for everyone.** Which two jobs to compare is the estate's, so nobody compares the wrong
  pair, and each names the files and stores its settings come from. No setting's name or value is
  held, so none is stale. A store outside any Repository, such as the CI system's own variables, is
  read there.

### What software makes up this Application?

Terms: Application, Environment, `placedUnder`, `deployedInto`, `instantiatedFrom`, State,
`provisionedFor`, `declaredFor`, `appliedFrom`, Declared Resource, `partOf`, Component, `requires`,
`implementedIn`.

- **Start with.** Application: the one asked about.
- **Walk.**
  1. Environment `placedUnder` Application; State `provisionedFor` Application; Declared Resource
     `declaredFor` Application
  2. Deployed Instance `deployedInto` Environment; State `provisionedFor` Environment, Deployed
     Instance; Declared Resource `declaredFor` Environment
  3. Deployed Instance `instantiatedFrom` Component; State `appliedFrom` Component; Declared
     Resource `partOf` Component
  4. Component `requires` Component
  5. Component `implementedIn` Repository
- **Estate returns.** The Components the Instances in its Environments are `instantiatedFrom`; the
  Components of the States `provisionedFor` it, one of its Environments, or one of its Instances,
  and of the Declared Resources `declaredFor` it or one of its Environments; and every Component
  those `requires`, directly or through others, each with the Repository it is `implementedIn` and
  its kind. Repositories whose requirements have not been read are reported as not read.
- **Last mile.** None. Following `requires` may take more than one step.
- **Same for everyone.** Membership is walked, never stored. Shared infrastructure code, which is
  for a Core Infrastructure, is not returned, and public software an Instance runs is named by its
  image reference, not as a Component.

## Deployments and pipelines

### What commit of the service is in prod, and does it include my fix?

Terms: Environment, `deployedInto`, `deployedFrom`, Declared Version, `writesPath`, `writesField`,
`atCommit`, `declaredValue`; `instantiatedFrom`, Component, `builds`, `tagScheme`, `implementedIn`;
`deployTarget`; git history (tool).

- **Start with.** Deployed Instance: `user-svc` in prod, one for each cluster it is deployed to.
- **Walk.**
  1. Deployed Instance `deployedInto` Environment
  2. Deployed Instance `deployedFrom` Repository
  3. Deployed Instance `instantiatedFrom` Component
  4. Pipeline `builds` Component
  5. Component `implementedIn` Repository
- **Estate returns.** Each Declared Version on the Instance's `deployedFrom`:
  `services/user-svc/values-prod.yaml` at commit `abc123`, field `userServiceImageTag`, and the
  value there, `main-851dfd9c`; the `code` Component it is `instantiatedFrom`; the Pipeline that
  `builds` that Component, with its tag scheme, `$CI_COMMIT_SHA`; and the Repository the Component
  is `implementedIn`, whose commit the tag names. On two clusters there are two Instances, each with
  its own Declared Version, so the answer is given for each `deployTarget`.
- **Last mile.** Apply the scheme to the value to get the commit; ask the git host whether that
  commit of the Repository contains the fix, starting from the merge commit of the fix's pull
  request, since a squash merge leaves the fix's own commits out of the default branch.
- **Same for everyone.** Path, field, commit, value, and scheme are pinned, so the answer is the
  same whatever a checkout is at. The honest answer is "declared as of", never "running": what is
  running is a query to the tool that observes it.

### Which pipelines deployed unsuccessfully?

Terms: Pipeline; `observedBy` a CI system; `deploys`, `applies`; CI system (tool).

- **Start with.** Pipeline: every one that deploys or applies anything.
- **Walk.**
  1. Pipeline `deploys` Deployed Instance; Pipeline `applies` State, Component
  2. Pipeline `observedBy` External System, Deployed Instance
- **Estate returns.** Every Pipeline that `deploys` or `applies` anything, and what its CI system
  knows it by: its repository and path for GitHub Actions or GitLab, which its key already holds, or
  the job, project, or pipeline name `observedBy` carries for Jenkins, CircleCI, or Buildkite.
- **Last mile.** One query per CI system for recent runs by those identifiers.
- **Same for everyone.** The identifiers are the same strings for everyone; the CI system is
  the source of truth for runs. Without them, "ask Jenkins" has nothing to ask with.

### Which pipeline jobs fail the most, and why?

Terms: Pipeline, jobs on edges; `observedBy` a CI system; `deploys`, `applies`; CI system and
logs (tool).

- **Start with.** Pipeline: every one.
- **Walk.**
  1. Pipeline `observedBy` External System, Deployed Instance
  2. Pipeline `deploys` Deployed Instance; Pipeline `applies` State, Component
- **Estate returns.** The Pipelines with their CI identifiers; the job names on each edge.
- **Last mile.** Run history grouped by job from the CI system; the "why" is reading logs.
- **Same for everyone.** Job names on edges are the job names the CI system reports.

### Show me every app that changed in the last 24 hours, with links to the pipelines.

Terms: Application, Environment, `placedUnder`, `deployedInto`, `instantiatedFrom`, Component,
`componentPath`, `implementedIn`; Pipeline, `declaredIn`; `observedBy` a CI system; git and CI
system (tool).

- **Start with.** Application: every one.
- **Walk.**
  1. Environment `placedUnder` Application
  2. Deployed Instance `deployedInto` Environment
  3. Deployed Instance `instantiatedFrom` Component
  4. Component `implementedIn` Repository
  5. Pipeline `declaredIn` Repository
  6. Pipeline `observedBy` External System, Deployed Instance
- **Estate returns.** For each Application, the Environments `placedUnder` it, the Instances
  `deployedInto` those, and the Components they are `instantiatedFrom`, each with its path and the
  Repository it is `implementedIn`; and the Pipelines `declaredIn` each Repository, with the
  identifiers their CI system knows them by. The answer is per Repository.
- **Last mile.** `git log` per repository since yesterday; where a Repository holds several
  Components, one read of the change for which it touched; run links from the CI system by
  identifier.
- **Same for everyone.** The set of repositories and paths is the estate's; the links are the CI
  system's URLs for pinned identifiers.

### Which recent deployments changed both infrastructure and application behavior?

Terms: `deploys` and `applies` with their variables; `deployedFrom` and its Declared Version;
Declared Resource address; `appliedFrom`, `partOf`, `declaredIn`; git diff (tool).

- **Start with.** Pipeline: every one that deploys or applies anything.
- **Walk.**
  1. Pipeline `deploys` Deployed Instance; Pipeline `applies` State, Component
  2. Deployed Instance `deployedFrom` Repository; State `appliedFrom` Component
  3. Declared Resource `partOf` Component; Declared Resource `declaredIn` Repository
- **Estate returns.** The `deploys` and `applies` edges, the variables each job sets, such as one
  selecting infrastructure or configuration, and the paths that declare each version; every Declared
  Resource's address in the same Repository.
- **Last mile.** For each run's commit, diff it: did it touch a resource declaration and
  application code?
- **Same for everyone.** Declared addresses are what classify a diff as infrastructure; without
  them it is a guess by directory name.

### Who triggered the last rollout of a service? What commit, pipeline, and resources changed?

Terms: Deployed Instance, `deploys`, Pipeline, `job`, `observedBy` a CI system; `deployedFrom` and
its Declared Version, `instantiatedFrom`, Component, `builds`, `tagScheme`, `implementedIn`,
Repository; `applies`, State, `madeBy`, Deployed Resource, `provisionedFor`, Declared Resource,
`partOf`, `declaredAs`; CI system and git (tool).

- **Start with.** Deployed Instance: the service that was rolled out, such as `user-svc` in prod.
- **Walk.**
  1. Pipeline `deploys` Deployed Instance; Deployed Instance `deploys` Deployed Instance
  2. Pipeline `observedBy` External System, Deployed Instance
  3. Deployed Instance `deployedFrom` Repository; Deployed Instance `instantiatedFrom` Component
  4. Component `implementedIn` Repository; Pipeline `builds` Component
  5. Pipeline `applies` State, Component; Deployed Instance `applies` State, Component
  6. Deployed Resource `madeBy` State; Declared Resource `partOf` Component; Deployed Resource
     `declaredAs` Declared Resource; Deployed Resource `provisionedFor` Deployed Instance
- **Estate returns.** The Pipeline and job that `deploys` the Instance, with the identifiers its CI
  system knows it by (`observedBy`), which is where the last rollout is looked up. For the commit:
  the file on the Instance's `deployedFrom` that declares its version, the Component it is
  `instantiatedFrom` with the Repository that Component is `implementedIn`, and the tag scheme of
  the Pipeline that `builds` it. For the resources: each State the same job `applies`, with the
  Deployed Resources `madeBy` it; and, for a chart or manifests it `applies`, the Declared Resources
  in them and the Deployed Resources `provisionedFor` this Instance, such as its load balancer.
  Where a deployment controller `deploys` the Instance, there is no job, and the rollout is the last
  change to the file that declares the version.
- **Last mile.** Ask the CI system for that job's last run, which says who started it, when, and at
  which commit; for a controller, ask git who merged the last change to the file. Apply the tag
  scheme to the declared version for the commit of the software. Which of those resources that run
  changed is read from the run.
- **Same for everyone.** The Pipeline, the job, and the file are the estate's, so nobody looks up a
  different rollout. "Who" never enters the estate: the CI system or git answers it to someone
  authorized to ask.

## Change and incidents

### What was the last error in prod?

Terms: Environment, `deployedInto`, `observedBy` and its identifiers; monitoring tool
(tool).

- **Start with.** Environment: prod.
- **Walk.**
  1. Deployed Instance `deployedInto` Environment
  2. Deployed Instance `observedBy` External System, Deployed Instance, Deployed Resource;
     Environment `observedBy` External System, Deployed Instance, Deployed Resource
- **Estate returns.** Each Instance `deployedInto` prod, the tool it is `observedBy`, and the
  identifiers the tool knows it by, `service.name` and `deployment.environment` in the tool's terms.
- **Last mile.** One query to the tool with those identifiers.
- **Same for everyone.** The identifiers are the same strings for everyone, as the tool spells
  them; the estate never holds an error. Without them, the join to the tool is a guess.

### Top three deployments last week that spiked error rates, with links to their pipelines.

Terms: `deploys`, Pipeline; `observedBy` identifiers on both; monitoring tool and CI
system (tool).

- **Start with.** Deployed Instance: every one a tool observes.
- **Walk.**
  1. Deployed Instance `observedBy` External System, Deployed Instance, Deployed Resource
  2. Pipeline `deploys` Deployed Instance; Deployed Instance `deploys` Deployed Instance
  3. Pipeline `observedBy` External System, Deployed Instance
- **Estate returns.** Instances with monitoring identifiers; their deploy edges; Pipelines with
  CI identifiers.
- **Last mile.** Error series from the tool, run times from the CI system, correlate, rank.
- **Same for everyone.** Both queries are by pinned identifiers; the ranking is arithmetic
  over the same inputs.

### What changed in production since yesterday that explains the latency spike?

Terms: `deployedFrom` and its Declared Version; Declared Resource, `declaredAs`, `runsOn`,
`connectsTo`, `provisionedFor`, `declaredFor`, `observedBy` identifiers; `deployedInto`, `madeBy`;
git diff and monitoring tool (tool).

- **Start with.** Environment: prod.
- **Walk.**
  1. Deployed Instance `deployedInto` Environment
  2. Deployed Instance `deployedFrom` Repository; Deployed Instance `observedBy` External System,
     Deployed Instance, Deployed Resource
  3. Deployed Instance `runsOn` Deployed Resource; Deployed Instance `connectsTo` Deployed Resource,
     Deployed Instance, External System
  4. Deployed Resource `declaredAs` Declared Resource; Deployed Resource `madeBy` State
  5. State `provisionedFor` Core Infrastructure; Deployed Resource `provisionedFor` Core
     Infrastructure; Declared Resource `declaredFor` Core Infrastructure
- **Estate returns.** Prod's Instances and the pinned paths that declare their versions; the
  resources they `runsOn` and `connectsTo`, with the declared address each is `declaredAs`, and the
  Core Infrastructure the shared ones are for; the monitoring identifiers.
- **Last mile.** `git diff` at the pinned paths since yesterday; latency from the tool.
- **Same for everyone.** The set of paths to diff is the estate's, so nobody diffs a different
  set.

### What is impacted if this Component changes?

Terms: Component, `componentPath`, `requires`, `instantiatedAs`, `deployedInto`, `deployedFrom` and
its Declared Version, `connectsTo`, `runsOn`, `within`, `appliedFrom`, State, `provisionedFor`,
`declaredFor`, `madeBy`, Declared Resource, `partOf`, `declaredAs`, `ownedBy`; `instantiatedFrom`,
`placedUnder`; git diff and file reads (tool).

- **Start with.** Component: the one that changes.
- **Walk.**
  1. Component `requires` Component
  2. Deployed Instance `instantiatedFrom` Component; State `appliedFrom` Component; Declared
     Resource `partOf` Component
  3. Deployed Instance `deployedInto` Environment, Core Infrastructure; Deployed Instance
     `deployedFrom` Repository; Deployed Instance `connectsTo` Deployed Instance
  4. State `provisionedFor` Application, Environment, Core Infrastructure, Deployed Instance;
     Deployed Resource `provisionedFor` Application, Environment, Core Infrastructure, Deployed
     Instance; Declared Resource `declaredFor` Application, Environment, Core Infrastructure;
     Deployed Resource `madeBy` State; Deployed Resource `declaredAs` Declared Resource
  5. Deployed Instance `connectsTo` Deployed Resource; Deployed Instance `runsOn` Deployed Resource;
     Deployed Resource `within` Deployed Resource
  6. Component `ownedBy` Team; Environment `placedUnder` Application; Application `ownedBy` Team
- **Estate returns.** Every Component that `requires` it, directly or through others. For it and
  each of those: its Instances, with their Scope and declared version; what `connectsTo` each of
  those Instances; its States, with what they are `provisionedFor` and the Deployed Resources they
  list; its Declared Resources, with what those no State covers are `declaredFor` and the
  Deployed Resources `declaredAs` them; and the one Team that owns it. For each Declared Resource
  the Component holds and each Deployed Resource its States list, every Instance that `connectsTo`
  it, or `runsOn` it or something `within` it, with its Environment and owner. Beside those, labeled
  as sharing a resource, every other Instance that `connectsTo` a resource one of the Component's
  Instances `connectsTo`, such as the reader of a queue it writes to.
- **Last mile.** Narrow it to the part that changed, such as one route and the callers of that
  route, and check whether each has taken the changed version: reads of the change and of the cited
  files.
- **Same for everyone.** The answer is for a whole Component: it is what a change could affect,
  never a claim that it does. It covers a library, a shared module, and a shared chart alike. It is
  one step from the Component's own Instances and resources, and the estate does not say how many
  steps to follow: whoever asks decides, and each result can be asked about in turn. Repositories
  whose requirements have not been read are reported as not read, never as not impacted. A changed
  file inside no Component's path, such as a lockfile at the root of a Repository, may affect every
  Component at or below its directory, and is never reported as no impact.

### Were there config changes in critical components of an app that explain pod thrashing in a cluster?

Terms: Application, `placedUnder`, Environment, `deployedInto`, `deployedFrom`, `connectsTo`,
`readsSecretsFrom`, `runsOn`; `within`; git diff and cluster events (tool).

- **Start with.** Application or Deployed Resource: the application, and the cluster its pods thrash
  in.
- **Walk.**
  1. Environment `placedUnder` Application
  2. Deployed Instance `deployedInto` Environment
  3. Deployed Instance `runsOn` Deployed Resource; Deployed Resource `within` Deployed Resource
  4. Deployed Instance `connectsTo` Deployed Resource, Deployed Instance, External System; Deployed
     Instance `readsSecretsFrom` Deployed Resource, Deployed Instance, External System
  5. Deployed Instance `deployedFrom` Repository
- **Estate returns.** The Instances `deployedInto` the Environments `placedUnder` the Application
  that `runsOn` that cluster or a resource `within` it; what each `connectsTo` and
  `readsSecretsFrom`, with paths; the paths on each one's `deployedFrom` that declare its version.
- **Last mile.** Diff those paths; read cluster events from the tool.
- **Same for everyone.** "Critical" is the practitioner's word: the estate lists, it does not
  rank. Dependencies, what a workload reaches, are what blast radius is made of.

## Cost

### How much does prod cost per month, and what are the most expensive resources?

Terms: Deployed Resource, `madeBy`, State, `provisionedFor`, `deployedInto`, `runsOn`, `within`,
Cloud Account; cost store (tool).

- **Start with.** Environment: prod.
- **Walk.**
  1. Deployed Instance `deployedInto` Environment; State `provisionedFor` Environment; Deployed
     Resource `provisionedFor` Environment
  2. State `provisionedFor` Deployed Instance; Deployed Resource `provisionedFor` Deployed Instance;
     Deployed Resource `madeBy` State
  3. Deployed Instance `runsOn` Deployed Resource
  4. State `provisionedFor` Core Infrastructure; Deployed Resource `provisionedFor` Core
     Infrastructure
  5. Deployed Resource `within` Cloud Account
- **Estate returns.** The Deployed Resources for prod or one of its Instances, by provider id, with
  what each is for; those for the Core Infrastructure prod's Instances run on, as shared; the States
  and the resources no State lists whose purpose is not known, whose cost may be prod's and is not
  counted as it; the Cloud Accounts all of these are `within`, for charges that belong to no
  resource.
- **Last mile.** Sum the rows those provider ids match and sort; report shared Core Infrastructure
  cost as shared.
- **Same for everyone.** Provider ids and what each resource is for are pinned. How shared
  cost is split is decided downstream of the estate, so the estate's answer is the exact cost of
  what is provisioned for prod plus the shared cost beside it, never a silent split.

### What does a service cost across every environment?

Terms: Component, `instantiatedAs`, State, `provisionedFor`, Deployed Resource, `madeBy`, `runsOn`,
`resourceType`; `instantiatedFrom`; cost store (tool).

- **Start with.** Component: the service, as the code that is built.
- **Walk.**
  1. Deployed Instance `instantiatedFrom` Component
  2. State `provisionedFor` Deployed Instance; Deployed Resource `provisionedFor` Deployed Instance;
     Deployed Instance `runsOn` Deployed Resource
  3. Deployed Resource `madeBy` State
- **Estate returns.** The Component's Instances; the Deployed Resources for those Instances,
  themselves or through their State, such as a queue or a load balancer; and each resource one of
  them `runsOn` whose type only ever hosts one Instance, such as a function or a container service,
  never a cluster or a machine. Each resource is there once. Beside them, labeled as shared,
  everything else that a State listing such a resource lists.
- **Last mile.** Sum the rows of the first set, by provider id.
- **Same for everyone.** Whether a type hosts one Instance is a property of the type, copied exactly
  from its source. Shared cost is reported beside the sum and never split.

### Show me the resources whose cost went up the most in the last 30 days.

Terms: Deployed Resource, `madeBy`, `declaredAs`; `provisionedFor`, `declaredFor`; cost store
(tool).

- **Start with.** Deployed Resource: every one.
- **Walk.**
  1. Deployed Resource `madeBy` State; Deployed Resource `declaredAs` Declared Resource
  2. State `provisionedFor` Application, Environment, Core Infrastructure, Deployed Instance;
     Deployed Resource `provisionedFor` Application, Environment, Core Infrastructure, Deployed
     Instance; Declared Resource `declaredFor` Application, Environment, Core Infrastructure
- **Estate returns.** Every Deployed Resource by provider id, with the State it is `madeBy`, what it
  is for, and the Declared Resource it is `declaredAs`.
- **Last mile.** Two periods from the cost store, diff, rank, climb through what each is for.
- **Same for everyone.** Rows land by provider id, the same string the cost store carries. A
  Deployed Resource for nothing the estate can name is unattributed spend, never "other".

### What is deployed that no declaration accounts for, and what does it cost?

Terms: Deployed Resource, `declaredAs`, `madeBy`, State, `provisionedFor`, `appliedFrom`, `within`,
Cloud Account, `ownedBy`; cost store (tool).

- **Start with.** Deployed Resource: every one with no current `declaredAs`.
- **Walk.**
  1. Deployed Resource `madeBy` State; Deployed Resource `within` Cloud Account; Deployed Resource
     `provisionedFor` Application, Environment, Core Infrastructure, Deployed Instance
  2. State `appliedFrom` Component; State `provisionedFor` Application, Environment, Core
     Infrastructure, Deployed Instance; Cloud Account `ownedBy` Team
- **Estate returns.** Every Deployed Resource with no current `declaredAs`, by provider id, with the
  source that reported it and as of when, and the Cloud Account it is `within` with the Team that
  account is `ownedBy`, in three lists: those a State lists whose Component's code the scan has not
  read; those a State lists where having no declaration is normal, because the Component is a
  program or a templated chart or no Repository in the estate holds it; and those `madeBy` no State,
  reported only by the provider or confirmed by a practitioner. Also the sources the scan read, so
  one whose declaration sits somewhere unread is told apart from one nothing the scan read declares.
- **Last mile.** Sum each one's rows from the cost store by provider id.
- **Same for everyone.** The set is a query over the graph, never a search of the cloud, and each
  member cites what reported it. Whether it was built by hand, imported, or declared somewhere
  unread is said by what the scan read, not guessed. One still climbs to what it is for, where it or
  its State says so; one that is for nothing the estate can name has its cost on its Cloud Account,
  reported as unattributed, and that account's Team is who to ask.

### What spend could a change to this declaration affect?

Terms: Declared Resource, `partOf`, Component, `requires`, `appliedFrom`, State, `declaredAs`,
`madeBy`, Deployed Resource; git diff and cost store (tool).

- **Start with.** Declared Resource: each one the change touches.
- **Walk.**
  1. Declared Resource `partOf` Component
  2. Component `requires` Component
  3. Deployed Resource `declaredAs` Declared Resource; State `appliedFrom` Component
  4. Deployed Resource `madeBy` State
- **Estate returns.** For each Declared Resource whose cited lines a change touches, the Deployed
  Resources `declaredAs` it by provider id, each with its State and as of that State's last read
  record. For a change to a module, the same for each Component that `requires` it. For a Component
  that is a program or a templated chart, which has no Declared Resources, everything its States
  list. A State whose record has not been read is named as unread.
- **Last mile.** Diff the change for the files it touches; sum each touched Deployed Resource's
  recent rows from the cost store. A block the change adds is new spend of unknown size.
- **Same for everyone.** The declarations a change touches are found by citation, never by
  evaluating the code, and what they made is what the States list. Whether the change updates or
  replaces each one is a plan's answer, not the estate's.

## Capacity and dependencies

### Can I upgrade my EKS clusters from 1.28 to 1.32 without issues? Which pods need upgrading?

Terms: Core Infrastructure, `resourceType`, Declared Resource address, `declaredAs`, `madeBy`,
State, `provisionedFor`, `runsOn`, `within`, `deployedFrom`; file reads (tool).

- **Start with.** Deployed Resource: every cluster.
- **Walk.**
  1. Deployed Resource `declaredAs` Declared Resource; Deployed Resource `madeBy` State
  2. State `provisionedFor` Core Infrastructure; Deployed Resource `provisionedFor` Core
     Infrastructure
  3. Deployed Instance `runsOn` Deployed Resource; Deployed Resource `within` Deployed Resource
  4. Deployed Instance `deployedFrom` Repository
- **Estate returns.** Each cluster, a Deployed Resource with the declared address it is
  `declaredAs`, its `resourceType`, and the Core Infrastructure it is for; every Instance that
  `runsOn` it or a resource `within` it; the Repository each Instance is `deployedFrom`, with the
  path of its manifests.
- **Last mile.** Read the declared version at the commit; read each manifest for APIs removed
  by 1.32 against the model's own knowledge.
- **Same for everyone.** The set of manifests is the estate's. The version is a pinned read at
  the declared address, not a stored value.

### Can I scale a service from one pod to two without issues?

Terms: `connectsTo`; `deployedFrom`; manifest reads (tool).

- **Start with.** Deployed Instance: the service to scale.
- **Walk.**
  1. Deployed Instance `deployedFrom` Repository
  2. Deployed Instance `connectsTo` Deployed Instance, Deployed Resource, External System
- **Estate returns.** The path of its manifest, on its `deployedFrom`; what it `connectsTo`, and
  what connects to it.
- **Last mile.** Read the manifest for state, sessions, leader election; check dependencies
  for connection limits.
- **Same for everyone.** What a dependency means at runtime is the model's reading of the
  manifest the edge cites.

### Which workloads depend on the Redis cluster, and what happens if it is restarted?

Terms: `connectsTo`, `attachedTo`, `deployedInto`, Declared Resource, Deployed Resource,
`declaredAs`; manifest reads (tool).

- **Start with.** Deployed Resource or Declared Resource: one deployed cluster, or the block of code
  that declares it.
- **Walk.**
  1. Deployed Instance `connectsTo` Deployed Resource; Deployed Resource `attachedTo` Deployed
     Resource
  2. Deployed Instance `deployedInto` Environment
  3. Deployed Resource `declaredAs` Declared Resource
- **Estate returns.** Asked of one deployed cluster: everything that `connectsTo` it, with what each
  Instance is `deployedInto`; listed apart, the resources `attachedTo` it, such as a managed data
  transfer that reads it; and the sources the scan read. Asked of the declaration: the same for
  every cluster `declaredAs` it.
- **Last mile.** Nothing more to learn which workloads depend on it. What a restart does to each is
  a read of its cited manifest.
- **Same for everyone.** Dependencies are evidence-cited from configuration, never inferred from a
  name. One is recorded once both ends are known, so every dependency in the answer is real, and an
  empty answer says that none is known, never that there is none.

### If this secret store is down, which workloads and pipelines are affected?

Terms: `readsSecretsFrom`, Secret Read, `secretPath`, Deployed Instance, `deployedInto`, Pipeline,
`deploys`, `applies`, Deployed Resource, External System; manifest
and definition reads (tool).

- **Start with.** Deployed Resource or Deployed Instance or External System: the store: a managed
  one, a self-hosted one, or a hosted service.
- **Walk.**
  1. Deployed Instance `readsSecretsFrom` Deployed Resource, Deployed Instance, External System;
     Pipeline `readsSecretsFrom` Deployed Resource, Deployed Instance, External System
  2. Deployed Instance `deployedInto` Environment, Core Infrastructure; Pipeline `deploys` Deployed
     Instance; Pipeline `applies` State, Component
- **Estate returns.** Every Deployed Instance that `readsSecretsFrom` the store or a secret in it,
  with the path or name it reads and what it is `deployedInto`; every Pipeline that does, with the
  same, and what it `deploys` and `applies`, which cannot be changed through it while its secrets
  cannot be read; and the repositories the scan read, so one not read is named as not known.
- **Last mile.** Whether each reads at start, at each run, or keeps a copy that outlasts the outage:
  one read of its cited manifest or definition.
- **Same for everyone.** The set is a walk back over cited `readsSecretsFrom`, never a search for
  the store's hostname. What deploys the store is a different relation, so the Pipeline that
  installs it is not counted as reading from it. No secret's value is held.

### Which workloads lose their route out if this NAT gateway is removed?

Terms: Deployed Resource, `attachedTo`, `runsOn`, `deployTarget`; route reads (tool).

- **Start with.** Deployed Resource: the gateway.
- **Walk.**
  1. Deployed Resource `attachedTo` Deployed Resource
  2. Deployed Instance `runsOn` Deployed Resource
- **Estate returns.** The Deployed Resources joined to the gateway by `attachedTo` in either
  direction, its route tables, routes, and subnets, and those joined to them in turn, as
  candidates; the clusters and machines among them and the Instances that `runsOn` them; and,
  listed apart, the Instances with no `runsOn`, each with its `deployTarget`, because what it
  names is not known yet.
- **Last mile.** One read of the cited routes, for which of those candidates route through this
  gateway rather than merely sharing a network with it; routes the provider propagates from
  elsewhere are a query to the provider.
- **Same for everyone.** The one NAT gateway is its own entity, not a module call that declares
  three of them, so the walk starts from the same resource for everyone. A route is read where it
  is cited, never computed into an effective path.

### Which credential on this workstation do I activate to operate this, and with which tool?

Terms: Deployed Resource, Deployed Instance, `runsOn`, `within`, Cloud Account,
Workstation Identity, `actsOn`, `assumes`, Identity, `accessedAs`, `credentialName`; `deployedInto`,
`provisionedFor`, `madeBy`.

- **Start with.** Deployed Resource or Deployed Instance or Environment: the thing to operate, such
  as prod's state bucket, a function, prod's cluster, or a workload in it; or a whole Environment,
  for each thing in it.
- **Walk.**
  1. Deployed Instance `deployedInto` Environment; State `provisionedFor` Environment; Deployed
     Resource `provisionedFor` Environment; Deployed Resource `madeBy` State
  2. Deployed Instance `runsOn` Deployed Resource
  3. Deployed Resource `within` Deployed Resource, Cloud Account
  4. Workstation Identity `actsOn` Deployed Resource, Cloud Account
  5. Workstation Identity `assumes` Identity; Cloud Account `accessedAs` Identity
- **Estate returns.** The chain of what the thing is `within`, up to its Cloud Account, starting for
  a Deployed Instance at the resource it `runsOn`; each Workstation Identity on this workstation
  that `actsOn` one of them, nearest first, with what activates it, and the Identity it `assumes`
  where it assumes one; and the Identities that Cloud Account is `accessedAs`, with each credential
  name. Asked of an Environment, the same for each resource provisioned for it, itself or through
  its State, and each Deployed Instance `deployedInto` it, so that an Environment spanning accounts,
  clouds, and tools gets a credential per thing, not one for all.
- **Last mile.** None: activate the first credential and, where it acts on several accounts or
  clusters, point it at the one the walk matched, never at its stored default. Where several act on
  the same thing, one that `assumes` an Identity the account is `accessedAs` is the team's agreed
  one. Whether what it acts as holds a right there is the provider's answer, given when it is used.
  Where none acts on the thing, the local profile or context named as the Access's credential name
  is a candidate: one read of its own configuration says what it acts on and assumes.
- **Same for everyone.** The thing, its `within` chain, the Identities, and the accounts are read
  from the repositories at a commit and are the same for every reader. Which credentials act on them
  differs by workstation and is held only there: no graph that leaves a workstation carries a
  credential, and a sign-in as the practitioner's own user account is reached by what it acts on,
  never through an Identity for the person.

### Which account does each of prod's credentials sign in to, and what can it do there?

Terms: Environment, State, `provisionedFor`, `madeBy`, `runsOn`, `within`, Cloud Account,
`accessedAs`, `credentialName`, Identity; `deployedInto`; a local credential and the provider's
reads (tool).

- **Start with.** Environment: prod.
- **Walk.**
  1. Deployed Instance `deployedInto` Environment; State `provisionedFor` Environment; Deployed
     Resource `provisionedFor` Environment
  2. Deployed Instance `runsOn` Deployed Resource; Deployed Resource `madeBy` State
  3. Deployed Resource `within` Cloud Account
  4. Cloud Account `accessedAs` Identity
  5. Identity `within` Cloud Account
- **Estate returns.** The Cloud Accounts that prod's resources and what its Instances `runsOn` are
  `within`; the Identities each is `accessedAs`, with the credential name and the Cloud Account each
  Identity is itself `within`, each cited to the line it is read from, pinned to a commit.
- **Last mile.** Sign in with the local credential that maps to one, and ask the provider what it
  can do in that account now.
- **Same for everyone.** The accounts are read from what prod's things are within, and an Identity
  used in two accounts is on both, so no reader guesses which account a credential is for. An
  account with no `accessedAs` is reported as having none recorded. What a credential grants is the
  provider's, read live, never a value the estate holds.

### If this state bucket is exposed, which States' records does it expose?

Terms: State, `recordedIn`, `provisionedFor`, `madeBy`, Declared Resource, `declaredAs`,
`readsSecretsFrom`.

- **Start with.** Deployed Resource or External System: the exposed place: a bucket, or a hosted
  state service.
- **Walk.**
  1. State `recordedIn` Deployed Resource, External System
  2. State `provisionedFor` Application, Environment, Core Infrastructure, Deployed Instance;
     Deployed Resource `madeBy` State
  3. Deployed Instance `readsSecretsFrom` Deployed Resource; Pipeline `readsSecretsFrom` Deployed
     Resource
- **Estate returns.** Every State `recordedIn` the holder, with its location there and what it is
  `provisionedFor`; and, for each, the resources it lists, including those a secret is read from
  (`readsSecretsFrom`), whose values its record may hold.
- **Last mile.** Read the holder's access policy for who can read it.
- **Same for everyone.** The set is a walk over cited `recordedIn`, never a listing of the holder.
  The answer says how many States have no `recordedIn`, so an empty answer is not read as "nothing
  exposed".

### If this repository is compromised, what can it reach?

Terms: Pipeline; Identity, Declared Resource, `trusts`, `declaredAs`, `within`; the sources a scan
read; `declaredIn`; policy reads (tool).

- **Start with.** Repository: the compromised one.
- **Walk.**
  1. Pipeline `declaredIn` Repository
  2. Identity `trusts` Repository, Pipeline
  3. Identity `trusts` Identity
  4. Identity `declaredAs` Declared Resource; Identity `within` Cloud Account
- **Estate returns.** Three groups. First, every Identity that `trusts` the repository, one of its
  Pipelines, or anything already reached, with the Cloud Account or cluster each is `within`, each
  cited to its trust policy. Second, the roles that might trust it, each with its cited policy: an
  Identity whose policy covers a pattern of repositories or that has no `trusts` recorded, and every
  role or service account that is declared in code and that no Identity is `declaredAs`, so not
  matched to a real one yet. Third, what cannot be said: the repositories and accounts that hold
  roles and have not been read.
- **Last mile.** Read each cited policy in the second group for whether it covers the repository,
  and in the first for what the role permits.
- **Same for everyone.** The first group is a walk over recorded trust, never a search across the
  repositories that declare roles. A role is never reported as not reached because no `trusts` is
  recorded.

### Which pipelines act in this account, and as what?

Terms: Pipeline, Identity, `runsAs`, `within`, Cloud Account; policy reads (tool).

- **Start with.** Cloud Account: the one asked about.
- **Walk.**
  1. Identity `within` Cloud Account
  2. Pipeline `runsAs` Identity
- **Estate returns.** The Identities `within` the account, each Pipeline that `runsAs` one with
  the job that does, and the line each is read from, pinned to a commit.
- **Last mile.** Read each Identity's cited policy for what it permits.
- **Same for everyone.** Which job acts as which role is read from its definition at a commit,
  never from a run log or an audit trail, which are live and the provider's. A job whose role
  names a variable no cited file sets is not in the answer, and the answer does not claim it acts
  nowhere: it says that role is unread.

### Where is this identity declared, and what applies its declaration?

Terms: Identity, `declaredAs`, Declared Resource, `declaredIn`, `partOf`, Component,
`appliedFrom`, State, `provisionedFor`, `declaredFor`, `applies`.

- **Start with.** Identity: the one asked about.
- **Walk.**
  1. Identity `declaredAs` Declared Resource
  2. Declared Resource `declaredIn` Repository; Declared Resource `partOf` Component
  3. State `appliedFrom` Component; Pipeline `applies` Component; Deployed Instance `applies`
     Component
  4. State `provisionedFor` Application, Environment, Core Infrastructure, Deployed Instance;
     Declared Resource `declaredFor` Application, Environment, Core Infrastructure; Pipeline
     `applies` State; Deployed Instance `applies` State
- **Estate returns.** The Declared Resource the Identity is `declaredAs`, with the line that
  declares it, pinned to a commit; the Repository that resource is `declaredIn` and the Component it
  is `partOf`; what that Component's States are `provisionedFor`, or what the declaration is
  `declaredFor` where no State says; and what `applies` each State, with its job, or `applies` the
  Component, for a service account in a chart or manifests. For an Identity with no `declaredAs`, no
  declaration, and the answer says so.
- **Last mile.** Nothing more to learn where it is declared and what applies it. How it is
  configured is one read of the cited declaration.
- **Same for everyone.** The declaration is joined by the provider's identifier, never by a matching
  name.

### Which declared roles are unused in this estate?

Terms: Declared Resource, `resourceType`, `partOf`, Identity, `declaredAs`, `runsAs`,
`accessedAs`, `assumes`.

- **Start with.** Declared Resource: every one that declares a role or a service account.
- **Walk.**
  1. Identity `declaredAs` Declared Resource
  2. Deployed Instance `runsAs` Identity; Pipeline `runsAs` Identity; Cloud Account `accessedAs`
     Identity
  3. Declared Resource `partOf` Component
- **Estate returns.** The Declared Resources whose `resourceType` is a role's or a service
  account's, in two lists. First, those an Identity is `declaredAs` that no workload or pipeline
  `runsAs` and no Cloud Account is `accessedAs`. Second, those no Identity is `declaredAs`,
  reported as unresolved, not as unused: the identifier may be unread, or what acts as the role may
  be. Each comes with its declaring line and its Component. Components that are programs or
  templated charts declare no resources the estate holds, and are named as not covered.
- **Last mile.** For the first list, one query to the provider for whether the principal was used,
  by the Identity's identifier. The second list has no identifier to query by, so it ends there.
- **Same for everyone.** Both lists are relative to the sources the estate has read, which the
  answer names, so no reader takes "nothing read acts as it" for "nothing uses it".

## Network placement

Network questions use the walks the specification defines under Networks: placement, from an
Instance through the resource it `runsOn` to a subnet and the network it is `within`; and
attachment, from a network to the connectors, exits, and entries joined to it. Every step is between
things reported or confirmed to exist. Where one is not known yet, the answer says at which step the
walk stops, and never fills it in from the code, so dev and prod networks made by one block are
never mixed.

### Which networks does `checkout` in prod run in?

Terms: Environment, `deployedInto`, `runsOn`, `attachedTo`, `within`, `networkRole`; `deployTarget`.

- **Start with.** Deployed Instance: `checkout` in prod.
- **Walk.**
  1. Deployed Instance `deployedInto` Environment
  2. Deployed Instance `runsOn` Deployed Resource
  3. Deployed Resource `attachedTo` Deployed Resource
  4. Deployed Resource `within` Deployed Resource
- **Estate returns.** The resource the Instance `runsOn`, or, where that is not known yet, its
  `deployTarget`; the subnets that resource is `attachedTo` and the network each is `within`, or the
  network it is `attachedTo` directly; each step with its citation. Where a step is not known yet,
  the last one that is.
- **Last mile.** None.
- **Same for everyone.** Placement is a walk over cited references that ends at resources whose
  role is `network`, never a guess from a name or an address range.

### Which Deployed Instances run in this network?

Terms: `within`, `attachedTo`, `runsOn`, `networkRole`, `deployedInto`; `deployTarget`.

- **Start with.** Deployed Resource: the network.
- **Walk.**
  1. Deployed Resource `within` Deployed Resource
  2. Deployed Resource `attachedTo` Deployed Resource
  3. Deployed Instance `runsOn` Deployed Resource
  4. Deployed Instance `deployedInto` Environment, Core Infrastructure
- **Estate returns.** The subnets `within` the network; the resources `attachedTo` them or the
  network itself; the Instances that `runsOn` those resources, each with its Scope; and, listed
  apart, the Instances with no `runsOn`, each with its `deployTarget`, because what it names is not
  known yet.
- **Last mile.** Nothing more for what is deployed there. What is running in the network now is a
  query to the provider.
- **Same for everyone.** It is the placement walk read backwards, so the two directions agree.

### Which networks are prod's own, and which hold Instances of more than one Environment?

Terms: `networkRole`, `madeBy`, `provisionedFor`, `deployedInto`; the placement walk; `runsOn`,
`attachedTo`, `within`.

- **Start with.** Environment: prod.
- **Walk.**
  1. State `provisionedFor` Environment; Deployed Resource `provisionedFor` Environment; Deployed
     Instance `deployedInto` Environment
  2. Deployed Resource `madeBy` State; Deployed Instance `runsOn` Deployed Resource
  3. Deployed Resource `attachedTo` Deployed Resource; Deployed Resource `within` Deployed Resource
  4. State `provisionedFor` Core Infrastructure; Deployed Resource `provisionedFor` Core
     Infrastructure
- **Estate returns.** The networks that are for prod; for each network prod's Instances are placed
  in, what it is for, and the Scopes of every Instance placed in it.
- **Last mile.** None.
- **Same for everyone.** What it is for and what uses it, read from placement, are two facts,
  and the two are reported apart. A Core Infrastructure network only prod uses is not shared; an
  Environment's network that another Environment's Instances are placed in is use across
  Environments, a gap worth surfacing.

### Which account and region is this network in?

Terms: `within`, Cloud Account, `provider`, `region`, `declaredAs`.

- **Start with.** Deployed Resource: the network.
- **Walk.**
  1. Deployed Resource `within` Cloud Account
  2. Deployed Resource `declaredAs` Declared Resource
- **Estate returns.** The Cloud Account the network is `within`, or that it is not known yet, with
  that account's `provider`, which is the cloud; its `region` as the provider writes it, its own or,
  where none is reported for it, its declaration's, reported as read from the code.
- **Last mile.** None. Where no region is recorded, the answer says so, and it is one read of the
  cited declaration or one query to the provider by provider id.
- **Same for everyone.** The region is copied verbatim from a source, never read from a name or a
  provider id.

## Network connectivity

### Which networks is this network directly connected to, and through what?

Terms: `networkRole`, `attachedTo`, `within`, `declaredAs`; one read per connector (tool).

- **Start with.** Deployed Resource: the network.
- **Walk.**
  1. Deployed Resource `attachedTo` Deployed Resource; Deployed Resource `within` Deployed Resource
  2. Deployed Resource `declaredAs` Declared Resource
- **Estate returns.** The connectors attached to the network; the connectors chained to them; the
  networks at the other end of each chain; each connector with its declared address or provider id
  and its citation.
- **Last mile.** Whether each connector is a peering, a transit attachment, a tunnel, or a dedicated
  link: one read of its cited declaration.
- **Same for everyone.** Connectors are picked out by role, so a workload that reaches a database in
  another network is never counted as a connection between networks.

### Is network A connected to network B, and through which connectors?

Terms: `networkRole`, `attachedTo`, `within`, `declaredAs`; route reads and the provider (tool).

- **Start with.** Deployed Resource: the two networks.
- **Walk.**
  1. Deployed Resource `attachedTo` Deployed Resource; Deployed Resource `within` Deployed Resource
- **Estate returns.** Every chain of connectors that joins A and B without passing through a third
  network; apart from them, the paths that pass through a third network, as candidates.
- **Last mile.** Nothing more to learn whether they are connected. Whether traffic takes a chain, or
  passes on through a third network, is a read of the cited routes, and routes the provider
  propagates are a query to it.
- **Same for everyone.** "Connected" means joined by cited references. Effective reachability is
  never stored, so the estate's answer is the same for everyone and never claims that traffic flows.

### Which networks are connected to on-premises, and through which hybrid connector?

Terms: `networkRole`, `attachedTo`, External System, `provider`; `within`.

- **Start with.** External System: every one whose provider is `on-premises`.
- **Walk.**
  1. Deployed Resource `attachedTo` External System
  2. Deployed Resource `attachedTo` Deployed Resource; Deployed Resource `within` Deployed Resource
- **Estate returns.** Every chain of connectors that ends at an External System whose provider is
  `on-premises`, and the networks attached to it; apart from them, every connector whose chain ends
  only at another External System, such as an interconnection fabric.
- **Last mile.** None. For a link that ends at a fabric, what is beyond the fabric is outside the
  estate, and the answer says the link reaches a fabric.
- **Same for everyone.** The far side is an External System on a stable key, its address where it
  has one and its provider where it has none, its provider recorded as stated or confirmed and
  never guessed from an address range.

### Which networks are connected to the internet, and through which exit?

Terms: `networkRole`, `attachedTo`, `within`; route reads (tool).

- **Start with.** Deployed Resource: every network.
- **Walk.**
  1. Deployed Resource `attachedTo` Deployed Resource; Deployed Resource `within` Deployed Resource
- **Estate returns.** Each network's attached resources whose role is `exit`, with their citations.
- **Last mile.** Which subnets route through which exit: one read of the cited routes.
- **Same for everyone.** An exit is a resource cited where it is declared or reported, never
  inferred from a subnet's name.

### Which networks accept connections from the internet, and through which entry?

Terms: `networkRole`, `attachedTo`, `within`, `runsOn`; rule reads (tool).

- **Start with.** Deployed Resource: every network.
- **Walk.**
  1. Deployed Resource `attachedTo` Deployed Resource; Deployed Resource `within` Deployed Resource
  2. Deployed Instance `runsOn` Deployed Resource
- **Estate returns.** Each network's attached resources whose role is `entry`; what each is
  `attachedTo` behind it, and the Instances that `runsOn` those resources; the network's exits,
  which an entry may depend on.
- **Last mile.** Whether the cited security rules admit the traffic: one read of each. A machine
  given a public address by a setting on its subnet, rather than by a resource of its own, is found
  by one read of each cited subnet declaration in the network.
- **Same for everyone.** An entry is recorded where its declaration makes it internet-facing, cited,
  so the set of ways in does not depend on who searched for them.

### Which connectors are hubs?

Terms: `networkRole`, `attachedTo`, `within`.

- **Start with.** Deployed Resource: every connector.
- **Walk.**
  1. Deployed Resource `attachedTo` Deployed Resource; Deployed Resource `within` Deployed Resource
- **Estate returns.** Every connector, with the number of networks attached to it directly or
  through the connectors chained to it.
- **Last mile.** None. How many makes a hub is the asker's threshold.
- **Same for everyone.** The count is over cited attachments; no threshold is stored on the
  estate's behalf.

### What leaves the cloud over this dedicated link, and what is on the other side?

Terms: Deployed Resource, `attachedTo`, `within`, External System, `provider`, `networkRole`,
`runsOn`, `deployTarget`; route reads and the provider (tool).

- **Start with.** Deployed Resource: the link.
- **Walk.**
  1. Deployed Resource `within` Cloud Account; Deployed Resource `attachedTo` External System
  2. Deployed Resource `attachedTo` Deployed Resource
  3. Deployed Instance `runsOn` Deployed Resource
- **Estate returns.** The Cloud Account the link is `within`; the External System it is `attachedTo`
  on its far side, and who runs it; the gateways and networks joined to the link by `attachedTo` in
  either direction, and those joined to them in turn, as candidates; the clusters and machines among
  them and the Instances that `runsOn` them; and, listed apart, the Instances with no `runsOn`, each
  with its `deployTarget`, because what it names is not known yet.
- **Last mile.** One read of the cited routes, for which candidates route over the link; routes
  learned over the link from its far side are a query to the provider.
- **Same for everyone.** Every link that lands on the same far side reaches the same External
  System, so the walk ends at one node for everyone. What crosses the link at runtime is the
  tool's.

### Which networks in different accounts or clouds are connected, and through what?

Terms: Declared Resource, Deployed Resource, `declaredAs`, `attachedTo`, `within`, Cloud Account,
External System, `networkRole`.

- **Start with.** Deployed Resource: every network.
- **Walk.**
  1. Deployed Resource `within` Cloud Account
  2. Deployed Resource `attachedTo` Deployed Resource, External System; Deployed Resource `within`
     Deployed Resource
- **Estate returns.** The resources whose role is `network`, each `within` its Cloud Account; the
  connectors attached to them, including those whose references reach a network in another account
  or cloud directly; and every External System that resources in more than one account or cloud are
  `attachedTo`, each a place where those networks meet. Listed apart, each declared network that
  nothing reported is `declaredAs`, whose connections are not known yet.
- **Last mile.** Nothing more to learn which networks are connected and through what. Whether
  traffic between two of them takes a given path is a separate question, answered from the routes
  each side cites.
- **Same for everyone.** The paths are walks over reported references. Two clouds are
  connected only where one side's references reach the other directly or both reach the same
  External System, never by a guess from names or regions.

### How much traffic crossed this link or gateway last week?

Terms: `observedBy` and its identifiers, Deployed Resource, `madeBy`, `provisionedFor`; the
observing tool (tool).

- **Start with.** Deployed Resource: the link or gateway.
- **Walk.**
  1. Deployed Resource `observedBy` External System, Deployed Instance, Deployed Resource
  2. Deployed Resource `madeBy` State
  3. State `provisionedFor` Application, Environment, Core Infrastructure, Deployed Instance;
     Deployed Resource `provisionedFor` Application, Environment, Core Infrastructure, Deployed
     Instance
- **Estate returns.** The tool the link or gateway is `observedBy` and the
  identifiers the tool knows it by, as the tool spells them; what it is for.
- **Last mile.** One query to the tool with those identifiers.
- **Same for everyone.** The identifiers are the same strings for everyone, and the estate never
  holds a traffic volume, only the join to the tool that measures it.

## Cross-boundary dependencies

### Does `checkout`'s connection to `user-svc` cross a network, account, region, zone, or cloud?

Terms: `connectsTo`, `attachedTo`, `within`, Cloud Account, `provider`, `region`, `zone`,
`accountZone`, `networkRole`; the placement walk; `runsOn`; route reads and the provider (tool).

- **Start with.** Deployed Instance: `checkout` and `user-svc`.
- **Walk.**
  1. Deployed Instance `connectsTo` Deployed Instance
  2. Deployed Instance `runsOn` Deployed Resource
  3. Deployed Resource `attachedTo` Deployed Resource; Deployed Resource `within` Deployed Resource
  4. Deployed Resource `within` Cloud Account
- **Estate returns.** The `connectsTo` between the two Instances; the placement of each, and of a
  target that is a Deployed Resource placed the same way; each side's network, Cloud
  Account and its `provider`, `region`, and `zone` or `accountZone`; the chains of connectors that
  join the two networks.
- **Last mile.** Which chain the traffic takes: one read of the cited routes. Two `accountZone`
  values in different accounts are compared by one query per account for the stable identifiers
  of its zone names.
- **Same for everyone.** Each boundary is a comparison of recorded values: the cloud is the
  provider of the Cloud Account, a region or zone is crossed only where the values on the two sides
  share none, and zones are compared only in a form that means the same thing on both sides.

### If the `hub` connector is removed, which Instances lose a connection, and to what?

Terms: `networkRole`, `connectsTo`, `attachedTo`, `within`; the placement walk; `runsOn`; route
reads (tool).

- **Start with.** Deployed Resource: the `hub` connector.
- **Walk.**
  1. Deployed Resource `attachedTo` Deployed Resource; Deployed Resource `within` Deployed Resource
  2. Deployed Instance `runsOn` Deployed Resource
  3. Deployed Instance `connectsTo` Deployed Instance, Deployed Resource
- **Estate returns.** The networks joined through `hub`; every `connectsTo` from an Instance placed
  in one of them to a target placed in another; for each, the other chains of connectors that join
  the same two networks without passing through `hub`.
- **Last mile.** For a pair with another chain, whether its routes would take it: one read of the
  cited routes. A pair with none loses its connection as far as the estate records.
- **Same for everyone.** The pairs are a walk over cited references, and no effective route is
  computed on the estate's behalf.

### Which services depend on on-premises systems, and through which hybrid connector?

Terms: `connectsTo`, `attachedTo`, External System, `provider`, `instantiatedFrom`; the placement
walk; `runsOn`, `within`; route reads (tool).

- **Start with.** External System: every one whose provider is `on-premises`.
- **Walk.**
  1. Deployed Instance `connectsTo` External System
  2. Deployed Instance `instantiatedFrom` Component; Deployed Instance `runsOn` Deployed Resource
  3. Deployed Resource `attachedTo` Deployed Resource; Deployed Resource `within` Deployed Resource
  4. Deployed Resource `attachedTo` External System
- **Estate returns.** The Instances that `connectsTo` an External System whose provider is
  `on-premises`, each with the Components it is `instantiatedFrom`; the hybrid connectors attached
  to each Instance's networks.
- **Last mile.** Which of those connectors carries a dependency: one read of the cited routes for
  the system's address.
- **Same for everyone.** The dependency is read from the Instance's configuration, and the system
  is on-premises by its provider, as stated or confirmed, the same for every reader that records
  it.

## Network provenance and confirmation

### Which declaration declares this resource, and which pipeline applies it?

Terms: `declaredAs`, `declaredIn`, `partOf`, `madeBy`, `provisionedFor`, `declaredFor`, `applies`.

- **Start with.** Deployed Resource: the one asked about, such as a network, a connector, or a load
  balancer.
- **Walk.**
  1. Deployed Resource `declaredAs` Declared Resource; Deployed Resource `madeBy` State
  2. Declared Resource `declaredIn` Repository; Declared Resource `partOf` Component
  3. State `provisionedFor` Application, Environment, Core Infrastructure, Deployed Instance;
     Deployed Resource `provisionedFor` Application, Environment, Core Infrastructure, Deployed
     Instance; Declared Resource `declaredFor` Application, Environment, Core Infrastructure;
     Pipeline `applies` State, Component; Deployed Instance `applies` State, Component
- **Estate returns.** The Declared Resource it is, or is `declaredAs`, with its Repository, address,
  and Component; the State it is `madeBy`, where one lists it; what it is for; and the Pipeline and
  job, or the deployment controller, that `applies` that State, or that `applies` the chart or
  manifests declaring it, which leave no State.
- **Last mile.** None.
- **Same for everyone.** What applies it is a recorded relation, to its State or to the Component
  that declares it, never a search for which job applies a directory.

### Which agent recorded this network fact, and is it older than its declaration's last change?

Terms: `prov:wasDerivedFrom`, `prov:wasGeneratedBy`, `prov:wasAttributedTo`,
`prov:generatedAtTime`; git history (tool).

- **Start with.** The recorded fact.
- **Walk.** None: it is answered from where the fact was recorded and by whom.
- **Estate returns.** The fact's citation, pinned to a commit, or for a fact a provider reported,
  the report's as-of; the scan that generated it; the agent it is attributed to where an agent
  confirmed it; when it was generated.
- **Last mile.** One query to the git host for commits to the cited path since the pinned commit.
- **Same for everyone.** The answer names an agent, never a person, and the pinned commit is the
  same for every reader.

### Which networks and connectors are Core Infrastructure's rather than one Environment's?

Terms: `networkRole`, `madeBy`, `provisionedFor`, `declaredFor`, `declaredAs`.

- **Start with.** Deployed Resource: every network and connector.
- **Walk.**
  1. Deployed Resource `madeBy` State; Deployed Resource `declaredAs` Declared Resource
  2. State `provisionedFor` Application, Environment, Core Infrastructure, Deployed Instance;
     Deployed Resource `provisionedFor` Application, Environment, Core Infrastructure, Deployed
     Instance; Declared Resource `declaredFor` Application, Environment, Core Infrastructure
- **Estate returns.** Each Deployed Resource whose role is `network` or `connector`, with what it is
  for: an Environment, a Core Infrastructure, an Application, or a Deployed Instance; and those for
  nothing the estate can name. Apart from them, each declared one that nothing deployed is
  `declaredAs`, with what its declaration is `declaredFor`.
- **Last mile.** None.
- **Same for everyone.** What it is for is resolved one way. One whose purpose nothing states is
  reported as a gap, never counted as shared.

## A service in another network

### If `checkout` is deployed in another network, what does it need to connect to from there?

Terms: `connectsTo`, `attachedTo`, `networkRole`, `within`; the placement walk; `runsOn`.

- **Start with.** Deployed Instance or Deployed Resource: `checkout` where it runs today, and the
  other network.
- **Walk.**
  1. Deployed Instance `connectsTo` Deployed Instance, Deployed Resource, External System
  2. Deployed Instance `runsOn` Deployed Resource
  3. Deployed Resource `attachedTo` Deployed Resource; Deployed Resource `within` Deployed Resource
- **Estate returns.** What `checkout`'s Instance `connectsTo`, and the network each target is placed
  in; and the chains of connectors that join the other network to each target's network, or that
  none does, so that target needs a connection.
- **Last mile.** Nothing more to learn what needs a connection.
  Whether an existing chain would carry the traffic is a read of the cited routes.
- **Same for everyone.** It is answered from the graph as it stands, and no plan is stored. The
  other network is one the estate holds: where it is not known yet, every dependency needs a
  connection, and the answer says so.

### If `checkout` is no longer in this network, which connectors carry nothing else?

Terms: `connectsTo`, `attachedTo`, `networkRole`; the placement walk; `within`, `runsOn`.

- **Start with.** Deployed Resource: every connector in the chains between `checkout`'s network and
  what it `connectsTo`.
- **Walk.**
  1. Deployed Resource `attachedTo` Deployed Resource; Deployed Resource `within` Deployed Resource
  2. Deployed Instance `runsOn` Deployed Resource
  3. Deployed Instance `connectsTo` Deployed Instance, Deployed Resource
- **Estate returns.** Each of those connectors, with every other
  `connectsTo` between Instances and targets placed in the networks it joins.
- **Last mile.** None.
- **Same for everyone.** A connector with no other dependency across it is a count over cited
  references; what crosses it at runtime is a query to the tool that observes it.

## Network gaps

### Which Deployed Instances have no recorded network placement?

Terms: `runsOn`, `attachedTo`, `within`, `networkRole`; the sources a scan read; `deployTarget`.

- **Start with.** Deployed Instance: every one.
- **Walk.**
  1. Deployed Instance `runsOn` Deployed Resource
  2. Deployed Resource `attachedTo` Deployed Resource; Deployed Resource `within` Deployed Resource
- **Estate returns.** Every Instance with no placement path; for each, the resource it `runsOn` with
  its citation, or, where that is not known yet, its `deployTarget`; the sources the scan read.
- **Last mile.** Whether each resource attaches to a network at all: one read of its cited
  declaration.
- **Same for everyone.** "Attaches to no network" and "not recorded" are told apart by what was
  read, never assumed.

### Which connectors are reported deployed but declared nowhere?

Terms: Deployed Resource, `networkRole`, `declaredAs`, `within`, Cloud Account; cost store (tool).

- **Start with.** Deployed Resource: every connector, exit, and entry with no current `declaredAs`.
- **Walk.**
  1. Deployed Resource `within` Cloud Account
- **Estate returns.** Every Deployed Resource whose role is `connector`, `exit`, or `entry` and that
  has no current `declaredAs`, by provider id, with the source that reported it, as of when, and the
  Cloud Account it is `within`.
- **Last mile.** Nothing more for the connectors a source reported. A cost row that matches no
  Deployed Resource is from something no source the estate read reported; whether it is a connector
  is the row's own type, read in the cost store.
- **Same for everyone.** The set is a query over the graph, never a search of the cloud.

## Backup and recovery

Copy questions walk `copiedTo` from each Instance and resource and filter by the Copy's `copyKind`.
A copy is recorded between the real source and the real holder, cited to the code or the report that
says so. A copy of dev's database is never counted as a copy of prod's. Backups a provider keeps for
a resource have no other holder, so they are the resource's `managedBackup`. Which of the resources
they reach hold data is a read of each one's cited declaration: the estate records copies, not which
resources are data stores. A resource with no copy recorded is reported apart, as keeping none in
the repositories the estate read, as having one configured whose holder is not known yet, or as not
read (specification, section 8).

### If prod's data is deleted or corrupted, which copies survive it, and where are they?

Terms: `copiedTo`, `copyKind`, `managedBackup`, `region`, `within`, `madeBy`, `provisionedFor`,
`connectsTo`; `deployedInto`; declaration reads (tool).

- **Start with.** Environment: prod.
- **Walk.**
  1. Deployed Instance `deployedInto` Environment; State `provisionedFor` Environment; Deployed
     Resource `provisionedFor` Environment
  2. Deployed Resource `madeBy` State; State `provisionedFor` Deployed Instance; Deployed Resource
     `provisionedFor` Deployed Instance; Deployed Instance `connectsTo` Deployed Resource
  3. Deployed Instance `copiedTo` Deployed Resource, Deployed Instance, External System; Deployed
     Resource `copiedTo` Deployed Resource, Deployed Instance, External System
  4. Deployed Resource `within` Cloud Account
- **Estate returns.** Prod's Instances, such as a database deployed from a chart; the resources for
  prod or one of its Instances, and those prod's Instances `connectsTo`; for each, every holder it
  is `copiedTo` with `copyKind` `backup`, with the holder's Cloud Account and region and the Copy's
  `configuredBy`, each with its citation. For each resource, its `managedBackup` with its citation
  and as-of, in three groups: its provider keeps backups of it; its provider keeps none; and not
  known. The Instances and resources with no backup of either sort recorded, each as read or not
  read.
- **Last mile.** For a backup a provider keeps, how long it is kept and whether it outlives the
  deletion of the resource: one read of the cited declaration or of the provider. For a resource
  whose `managedBackup` is not known, the same read says whether there is one. For one with no
  backup, one read says whether it holds data.
- **Same for everyone.** A resource whose `managedBackup` is absent is reported as not known, never
  as unprotected. A replica is never counted as surviving a deletion, because the kind is read from
  the declaration that makes the copy and is on the relation, not inferred from a name such as
  `-backup`.

### If this account or region is lost, where else does prod's data exist?

Terms: `copiedTo`, `copyKind`, `managedBackup`, `region`, `within`; Cloud Account; Environment,
`deployedInto`, `runsOn`, State, `madeBy`, `provisionedFor`.

- **Start with.** Cloud Account or Deployed Resource: the lost account, or the resources in the lost
  region.
- **Walk.**
  1. Deployed Resource `within` Cloud Account
  2. Deployed Resource `madeBy` State; Deployed Instance `runsOn` Deployed Resource
  3. State `provisionedFor` Environment, Deployed Instance; Deployed Resource `provisionedFor`
     Environment, Deployed Instance; Deployed Instance `deployedInto` Environment
  4. Deployed Resource `copiedTo` Deployed Resource, Deployed Instance, External System; Deployed
     Instance `copiedTo` Deployed Resource, Deployed Instance, External System
- **Estate returns.** Prod's resources, for prod or one of its Instances, that are `within` the
  account or in the region, by their own values or, where they have none, their declaration's, and
  the Instances `deployedInto` prod that are placed there, through the resource each `runsOn`; for
  each, every holder it is `copiedTo` of either kind, as inside the lost account or region or
  outside it, by the holder's account and `region`, an Instance holder's being those of the resource
  it `runsOn`; each resource's other `region` values; the resources whose only backup is a
  `managedBackup`, listed apart as not known to be held outside; the copies whose holder's region is
  not recorded.
- **Last mile.** Nothing more to learn which copies are held outside. Whether a resource placed in
  several regions keeps a complete copy in each, rather than dividing its data between them, and
  where the backups a provider keeps for it are, is one read of its cited declaration or of the
  provider. A holder whose region is not recorded is one read of its declaration.
- **Same for everyone.** Inside and outside are `within` and the region overlap rule over values
  copied verbatim. Backups a provider keeps for a resource are never listed as a place outside
  without that read, because they are commonly lost with the account.

### If `orders-db`'s region fails, where is its replica, and what connects to the primary today?

Terms: `copiedTo`, `copyKind`, `region`, `within`, Cloud Account, `connectsTo`, `attachedTo`,
`deployedInto`, `runsOn`.

- **Start with.** Deployed Resource: `orders-db`, as deployed for the Environment asked about.
- **Walk.**
  1. Deployed Resource `copiedTo` Deployed Resource, Deployed Instance
  2. Deployed Resource `within` Cloud Account; Deployed Instance `connectsTo` Deployed Resource;
     Deployed Resource `attachedTo` Deployed Resource
  3. Deployed Instance `deployedInto` Environment, Core Infrastructure; Deployed Instance `runsOn`
     Deployed Resource
- **Estate returns.** Every holder `orders-db` is `copiedTo` with `copyKind` `replica`, with its
  region and the Cloud Account it is `within`, an Instance holder's through the resource it
  `runsOn`; every Instance that `connectsTo` `orders-db`, with its Scope and its region, through the
  resource it `runsOn`; and, listed apart, the resources `attachedTo` it, such as a managed data
  transfer that reads it, with their regions.
- **Last mile.** How failover promotes the replica and repoints its clients: one read of the cited
  declarations and of the connection configuration each `connectsTo` cites.
- **Same for everyone.** The replica is the one the declaration names, and the clients are the
  cited connections, never a guess from a hostname that looks regional.

### How is `orders-db` restored, and when did its restore last succeed?

Terms: `copiedTo`, `managedBackup`, `restoresFrom`, `restoresCopyOf`, Pipeline, `job`; CI runs
(tool).

- **Start with.** Deployed Resource or Deployed Instance: `orders-db`.
- **Walk.**
  1. Deployed Resource `copiedTo` Deployed Resource, Deployed Instance, External System; Deployed
     Instance `copiedTo` Deployed Resource, Deployed Instance, External System
  2. Pipeline `restoresFrom` Deployed Resource, Deployed Instance, External System; Deployed
     Resource `restoresFrom` Deployed Resource, Deployed Instance, External System; Deployed
     Instance `restoresFrom` Deployed Resource, Deployed Instance, External System
- **Estate returns.** Every holder `orders-db` is `copiedTo`, and `orders-db` itself where its
  `managedBackup` is `true`; every Pipeline, with its job, and every resource or Instance that
  `restoresFrom` each holder, with its definition path or declaration pinned to a commit: those
  whose Restore `restoresCopyOf` `orders-db`, those that name only other sources left out, and those
  that name none listed as candidates, because the holder keeps copies of more than `orders-db`; and
  every job whose Restore `restoresCopyOf` `orders-db` at a holder with no recorded copy of it, with
  that copy marked not recorded.
- **Last mile.** One query to the CI system, or the provider for a scheduled job that is a resource,
  for the latest run of that job and whether it passed.
- **Same for everyone.** The job is the one whose cited definition restores from the holder, and
  the run is the CI system's, queried by the pipeline and job, never a recollection.

### Which of prod's backups have no recorded restore job, and which jobs are tests?

Terms: `copiedTo`, `copyKind`, `managedBackup`, `restoresFrom`, `restoredBy`, `restoresCopyOf`;
Environment, `deployedInto`, State, `madeBy`, `provisionedFor`.

- **Start with.** Environment: prod.
- **Walk.**
  1. Deployed Instance `deployedInto` Environment; State `provisionedFor` Environment; Deployed
     Resource `provisionedFor` Environment
  2. Deployed Resource `madeBy` State; State `provisionedFor` Deployed Instance; Deployed Resource
     `provisionedFor` Deployed Instance
  3. Deployed Resource `copiedTo` Deployed Resource, Deployed Instance, External System; Deployed
     Instance `copiedTo` Deployed Resource, Deployed Instance, External System
  4. Pipeline `restoresFrom` Deployed Resource, Deployed Instance, External System; Deployed
     Resource `restoresFrom` Deployed Resource, Deployed Instance, External System; Deployed
     Instance `restoresFrom` Deployed Resource, Deployed Instance, External System
- **Estate returns.** Every backup of an Instance `deployedInto` prod, or of a resource for prod or
  one of its Instances: a holder it is `copiedTo` with `copyKind` `backup`, or the resource itself
  where its `managedBackup` is `true`, with what `restoresFrom` that holder, each job with its
  definition pinned to a commit and the sources its Restore `restoresCopyOf`, in three lists:
  backups a job names as restoring, backups whose holder a job restores from without naming its
  sources, which are candidates, and backups no job restores, counting a job that names only other
  sources as not restoring this one; the repositories the estate read, each at its commit.
- **Last mile.** Nothing more to learn which backups have no restore job. A candidate is settled by
  one read of the job's cited definition, and whether each job is a scheduled test or a recovery run
  only on demand is the same read, because the estate does not tell them apart.
- **Same for everyone.** "No restore job" means none in the repositories the estate read, each
  pinned to a commit, so two readers draw the same boundary; a job in a repository the estate has
  not read is outside it, and the answer says so.

## Retiring infrastructure

### What pushes to and pulls from this registry?

Terms: `deliversTo`, `pullsFrom`, `connectsTo`; `within`.

- **Start with.** Deployed Resource or Deployed Instance: the registry, managed or self-hosted.
- **Walk.**
  1. Deployed Resource `within` Deployed Resource
  2. Pipeline `deliversTo` Deployed Resource, Deployed Instance; Deployed Instance `pullsFrom`
     Deployed Resource, Deployed Instance
  3. Deployed Instance `connectsTo` Deployed Resource, Deployed Instance
- **Estate returns.** The image repositories `within` the registry; every Pipeline that `deliversTo`
  them with its job; every Deployed Instance that `pullsFrom` them with its image reference and pull
  secret name; everything that `connectsTo` the registry's hostname.
- **Last mile.** Nothing more for what is declared to push and pull. Whether anything pulled
  recently is a query to the registry, and a workload whose image is cached on its node may not have
  pulled for weeks.
- **Same for everyone.** The set is a walk over declared references, never a search for the
  hostname across repositories.

### What runs on this cluster, including what the platform installs?

Terms: `runsOn`, `deployedInto`, Core Infrastructure, Environment, `placedUnder`, Application;
`instantiatedFrom`, Component; `within`; `deployTarget`.

- **Start with.** Deployed Resource: the cluster.
- **Walk.**
  1. Deployed Resource `within` Deployed Resource
  2. Deployed Instance `runsOn` Deployed Resource
  3. Deployed Instance `deployedInto` Environment, Core Infrastructure; Deployed Instance
     `instantiatedFrom` Component
  4. Environment `placedUnder` Application
- **Estate returns.** Every Deployed Instance that `runsOn` the cluster or a resource `within` it,
  each with what it is `deployedInto`: an Environment, with the Application it is `placedUnder`, or
  the Core Infrastructure whose declaration installs it, such as an ingress controller or a CI
  runner; the Components each Instance is `instantiatedFrom`, or its image reference for public
  software; and, listed apart, the Instances with no `runsOn`, each with its `deployTarget`, because
  what it names is not known yet.
- **Last mile.** Nothing more for what is deployed there. What is running now is a query to the
  cluster.
- **Same for everyone.** Platform software has a Scope like any other, so it is never left out
  for lacking an Application.

### What breaks if this cluster is deleted?

Terms: `attachedTo`, `madeBy`, `provisionedFor`, `trusts`, `declaredAs`, `runsOn`; Deployed
Resource, Declared Resource; `within`, `applies`; `deployTarget`.

- **Start with.** Deployed Resource: the cluster.
- **Walk.**
  1. Deployed Instance `runsOn` Deployed Resource; Deployed Resource `within` Deployed Resource
  2. Deployed Resource `attachedTo` Deployed Resource
  3. Deployed Resource `madeBy` State
  4. Identity `trusts` Deployed Resource
  5. Identity `declaredAs` Declared Resource
  6. State `provisionedFor` Core Infrastructure; Deployed Resource `provisionedFor` Core
     Infrastructure; Pipeline `applies` State
- **Estate returns.** The Instances that `runsOn` it or a resource `within` it, and, listed apart,
  the Instances with no `runsOn`, each with its `deployTarget`, because what it names is not known
  yet; what it is `attachedTo`, its subnets and security groups, and whatever else is `attachedTo`
  those; the other resources its State lists, which are applied with it; every Identity that
  `trusts` its OIDC provider, with the block each is `declaredAs`; the declared roles that no
  Identity is `declaredAs`, listed apart, because their policy may name it; each one's as-of; the
  Core Infrastructure it is for, the Pipeline job that `applies` that State, and the commit its
  declaration was read at.
- **Last mile.** Read the cited declarations for what a shared resource would lose; whether each
  still exists is a query to the cloud. Before any plan or destroy from the declaring job, compare
  the declaration at its commit with the live resource: a resource changed from somewhere else,
  such as a cluster upgraded past the version its declaration names, makes that job's plan
  destructive or failing.
- **Same for everyone.** Shared use is read from references in declarations, never inferred from
  names, and anything not declared is a gap rather than "unaffected".

## Adding questions

Add them the way they come, without thinking. The ones that arrive without thinking are the ones
a practitioner asks every day. Each new question is written in the five parts above before any
term is added for it; a question that needs a term the ontology lacks is how a term gets
proposed.
