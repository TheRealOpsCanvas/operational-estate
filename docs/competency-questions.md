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
wrong". A question is written in three parts:

- **Estate returns.** The pointers: entities on stable keys, edges with their evidence, identifiers
  a tool knows a thing by, paths pinned to a commit.
- **Last mile.** What the model does with them: nothing, one read of a cited file at a pinned
  commit, or one query to a tool by a pinned identifier.
- **Same for everyone.** Why two readers get one answer: what is pinned, what is never
  interpreted on the estate's behalf.

A question whose last mile is a search fails, because a search is where two people get two
answers.

Five rules the questions are written against:

- **Connections, not interpretations.** The estate holds what a model cannot rebuild per
  prompt, with evidence citing where it was read, and never a reading of a file the model can
  open once pointed at it. A value copied verbatim at a pinned commit is not a reading.
- **The join, not the value.** For anything live, which tool, which identifier, as of when.
- **Every pointer is pinned.** A path at a commit, a field, a tool identifier. Never "the
  current file".
- **Identity is what evidence asserts.** Keys carry what the manifest or repository asserts;
  Application is attached by edges resolved by name; nothing infrastructural is in a key.
- **Nothing about a person.** Facts are attributed to the agent that asserted them, ownership
  is by Team, and "who" lives in the CI system or the identity provider, outside the estate.

Every question is stated against the graph alone. Each lists the terms it uses; `(tool)` marks the
live half that belongs to a tool or git.

## Topology and ownership

### Which code repositories deploy which application environments?

Terms: `deployedFrom`; Pipeline, `deploys`.

- **Estate returns.** Every Environment's `deployedFrom` Repositories; with pipelines, the Pipelines
  in those Repositories and their `deploys` edges per job.
- **Last mile.** None.
- **Same for everyone.** Committed facts on stable keys with the citation that established each.

### What deploys `user-svc` into prod?

Terms: Pipeline, `deploys` and its write location.

- **Estate returns.** The Instance; its `deploys` edge naming the Pipeline and job; the job's
  rule, cited.
- **Last mile.** None for "what". One read of the cited rule for "is it gated".
- **Same for everyone.** The job and its citation are pinned; nobody interprets the rule on the
  estate's behalf.

### What happens when I merge to `main` in this repository?

Terms: Pipeline, `triggers`, `deploys`; one file read (tool).

- **Estate returns.** From the Repository: its Pipeline, each `triggers` edge with the variables it
  sends and the target Pipeline's key. From the target Pipeline: its `deploys` edges per job and
  their targets.
- **Last mile.** Two steps on stable keys, then one read of the cited rule where the question
  turns on a gate.
- **Same for everyone.** A chain of connections on keys the model can re-resolve, rather than a
  computed verdict true at one reading of files nothing re-checks. An effective gate or a
  deployment path is deliberately not computed.

### What is this cloud resource for?

Terms: Deployed Resource, `madeBy`, Declared Resource, `appliedIn`, Stack, `provisionedFor`;
`instantiatedFrom`.

- **Estate returns.** The resource by provider id and the Stack it is `madeBy`, or by declared
  address and the Stack it is `appliedIn`; the Instance, Environment, Application, or Core
  Infrastructure that Stack is `provisionedFor`; from an Instance, `instantiatedFrom` Service, and
  from a Service, `memberOf` Application.
- **Last mile.** None. At most four hops.
- **Same for everyone.** What it is for is read from what applies its Stack, never a name match.
  A Deployed Resource `madeBy` no Stack is for nothing the estate can name, and the answer says
  so.

### What team owns this service or application?

Terms: Team, `ownedBy`.

- **Estate returns.** `ownedBy` Team, from a catalog file's `owner:` or a `team=` tag, cited, or as
  an agent confirmed it. Where it has none, the Teams that own the Repositories it is
  `implementedIn`, from their `CODEOWNERS`, as proposals and never as the answer.
- **Last mile.** None.
- **Same for everyone.** A Team carries no personal data; who is on it is outside the estate.
  A thing whose only owners are individuals has no Team owner, which is a gap.

### Which Environments are production, and what runs in them?

Terms: Environment, `environmentTier`, `inScope`, Stack, `provisionedFor`, `runsOn`.

- **Estate returns.** Every Environment whose confirmed `environmentTier` is `production`, with the
  agent that confirmed it; each one's Deployed Instances, the Stacks provisioned for it and what
  they declare and made, and the resources its Instances run on; and, apart from them, the
  Environments with no confirmed tier.
- **Last mile.** None.
- **Same for everyone.** The tier is confirmed once and attributed, never read from a name, so an
  Environment called `live` and one called `prod` answer the same way for every reader. One with no
  confirmed tier is reported as unconfirmed, never as not production.

### Which repositories hold software, and which hold infrastructure as code?

Terms: Repository, `hasCode`, `hasIaC`, `hasPipelines`, `implements`.

- **Estate returns.** Confirmed `hasCode` and `hasIaC` values with their attribution, and the
  Applications and Services each Repository implements, from which a reader counts how many it
  holds. Missing values are listed as unknown. A Repository confirmed
  to hold software with nothing recorded as `implementedIn` it, such as a library, is reported as
  holding software that implements nothing recorded, never as holding none.
- **Last mile.** None.
- **Same for everyone.** Each value is confirmed once against the repository's contents. Missing
  `implements` edges mean software not recorded, so the recorded relationships are not a substitute
  for the confirmation, and a Repository confirmed to hold no software, such as one holding only
  infrastructure as code or shared CI/CD definitions, is told apart from one whose software nobody
  recorded.

### Which repositories hold CI/CD definitions, and which hold none?

Terms: Repository, `hasPipelines`, `hasIaC`, Pipeline, `declaredIn`, `implements`.

- **Estate returns.** Confirmed `hasPipelines` values with their attribution, and the Pipelines
  `declaredIn` each Repository. Missing values are listed as unknown. A Repository confirmed to
  hold Pipelines, with `hasIaC` `false` and no software recorded, is reported as holding CI/CD
  definitions and no infrastructure as code, with its software not recorded, never as holding
  nothing else.
- **Last mile.** None.
- **Same for everyone.** Each value is confirmed once against the repository's contents. A
  Repository with no Pipelines recorded may hold definition files a scan did not read, so the
  recorded Pipelines are not a substitute for the confirmation, and a Repository confirmed to hold
  none is told apart from one nobody looked at.

### What does this software's former name refer to after a rename?

Terms: `key`, `name`, `alternateName`, `memberOf`, `placedUnder`, `inScope`, `instantiatedFrom`.

- **Estate returns.** The established entity with its current and alternate names, its unchanged
  key, and its existing relationships and dependents.
- **Last mile.** None. Multiple matches are reported with their identity scopes, not merged by name.
- **Same for everyone.** Renames and imports retain established keys and former names. A reader
  follows the same references before and after the rename, regardless of local identifiers.

### Where is the record of what this Stack made, and has it been read?

Asked of a root and the variable file it is applied with, a stack, or a Declared Resource, through
the Stack it is `appliedIn`.

Terms: Stack, `appliedIn`, `recordedIn`, Record, `recordLocation`, `localRecord`, Declared
Resource, Deployed Resource, `declaredAs`.

- **Estate returns.** The Stack; the holder it is `recordedIn` and the location in it as written,
  each cited to the lines that set it; the sources a scan read, so whether that record was read,
  and as of when; and the Deployed Resources it reported, each `declaredAs` a Declared Resource
  `appliedIn` the Stack. For a Stack with no `recordedIn`, the parts of the location no cited file
  sets, or that it carries `localRecord` `true`, which is a warning.
- **Last mile.** Read the record at the location, with a credential that reaches its holder.
- **Same for everyone.** The location is read from cited files and never guessed, and a Declared
  Resource with nothing `declaredAs` it is "record not read" until the record has been read, and
  "declared but not made" only after.

## Deployments and pipelines

### What commit of the service is in prod, and does it include my fix?

Terms: the `deploys` write location and declared value, `builds`; git history (tool).

- **Estate returns.** The deploy edge's write location, `services/user-svc/values-prod.yaml`
  at commit `abc123`, field `userServiceImageTag`, and the value declared there,
  `main-851dfd9c`; the build edge's tag scheme, `$CI_COMMIT_SHA`.
- **Last mile.** Apply the scheme to the value to get the commit; ask the git host whether that
  commit contains the fix, starting from the merge commit of the fix's pull request, since a
  squash merge leaves the fix's own commits out of the default branch.
- **Same for everyone.** Path, field, commit, value, and scheme are pinned, so the answer is the
  same whatever a checkout is at. The honest answer is "declared as of", never "running": what is
  running is a query to the tool that observes it.

### Which pipelines deployed unsuccessfully?

Terms: Pipeline; `observedBy` a CI system; CI system (tool).

- **Estate returns.** Every Pipeline that deploys, and what its CI system knows it by: its
  repository and path for GitHub Actions or GitLab, which its key already holds, or the job,
  project, or pipeline name `observedBy` carries for Jenkins, CircleCI, or Buildkite.
- **Last mile.** One query per CI system for recent runs by those identifiers.
- **Same for everyone.** The identifiers are the same strings for everyone; the CI system is
  the source of truth for runs. Without them, "ask Jenkins" has nothing to ask with.

### Which pipeline jobs fail the most, and why?

Terms: Pipeline, jobs on edges; `observedBy` a CI system; CI system and
logs (tool).

- **Estate returns.** The Pipelines with their CI identifiers; the job names on each edge.
- **Last mile.** Run history grouped by job from the CI system; the "why" is reading logs.
- **Same for everyone.** Job names on edges are the job names the CI system reports.

### Show me every app that changed in the last 24 hours, with links to the pipelines.

Terms: `implementedIn`; Pipeline; `observedBy` a CI system; git
and CI system (tool).

- **Estate returns.** Application to Services to the Repositories that implement them; each
  Repository's Pipelines with their CI identifiers.
- **Last mile.** `git log` per repository since yesterday; run links from the CI system by
  identifier.
- **Same for everyone.** The set of repositories is the estate's; the links are the CI
  system's URLs for pinned identifiers.

### Which recent deployments changed both infrastructure and application behavior?

Terms: `deploys` with its variables and write location; Declared Resource address; git
diff (tool).

- **Estate returns.** Recent `deploys` edges, the variables each job sets, such as one selecting
  infrastructure or configuration, and the paths they write; every Declared Resource's
  address in the same Repository.
- **Last mile.** For each run's commit, diff it: did it touch a resource declaration and
  application code?
- **Same for everyone.** Declared addresses are what classify a diff as infrastructure; without
  them it is a guess by directory name.

### Who triggered the last rollout of a service? What commit, pipeline, and resources changed?

Terms: `deploys` and its write location, `builds`; `observedBy` a CI system; CI
system and git (tool).

- **Estate returns.** The Instance, its deploy edge and pinned write path, the Pipeline with CI
  identifiers, the build's tag scheme.
- **Last mile.** The CI system says who and when; git says the commit; the diff at the pinned
  paths says the resources.
- **Same for everyone.** "Who" never enters the estate. The CI system answers it to someone
  authorized to ask.

## Change and incidents

### What was the last error in prod?

Terms: `observedBy` and its identifiers; monitoring tool
(tool).

- **Estate returns.** Each Instance in prod, the tool it is `observedBy`, and the identifiers
  the tool knows it by, `service.name` and `deployment.environment` in the tool's terms.
- **Last mile.** One query to the tool with those identifiers.
- **Same for everyone.** The identifiers are the same strings for everyone, as the tool spells
  them; the estate never holds an error. Without them, the join to the tool is a guess.

### Top three deployments last week that spiked error rates, with links to their pipelines.

Terms: `deploys`, Pipeline; `observedBy` identifiers on both; monitoring tool and CI
system (tool).

- **Estate returns.** Instances with monitoring identifiers; their deploy edges; Pipelines with
  CI identifiers.
- **Last mile.** Error series from the tool, run times from the CI system, correlate, rank.
- **Same for everyone.** Both queries are by pinned identifiers; the ranking is arithmetic
  over the same inputs.

### What changed in production since yesterday that explains the latency spike?

Terms: `deploys` and its write location; Declared Resource, `declaredAs`, `runsOn`, `connectsTo`,
`provisionedFor`, `observedBy` identifiers; git diff and monitoring tool (tool).

- **Estate returns.** Prod's Instances and their pinned write paths; the resources they `runsOn`
  and `connectsTo`, with the declared address each is `declaredAs`, and the Core Infrastructure the
  Stacks of the shared ones are provisioned for; the monitoring identifiers.
- **Last mile.** `git diff` at the pinned paths since yesterday; latency from the tool.
- **Same for everyone.** The set of paths to diff is the estate's, so nobody diffs a different
  set.

### Were there config changes in critical components of an app that explain pod thrashing in a cluster?

Terms: `connectsTo`, `readsSecretsFrom`, `runsOn`; git diff and cluster events
(tool).

- **Estate returns.** The Application's Instances that `runsOn` that cluster or a resource `within`
  it; what each `connectsTo` and `readsSecretsFrom`, with paths; their deploy write paths.
- **Last mile.** Diff those paths; read cluster events from the tool.
- **Same for everyone.** "Critical" is the practitioner's word: the estate lists, it does not
  rank. Dependencies, what a workload reaches, are what blast radius is made of.

## Cost

### How much does prod cost per month, and what are the most expensive resources?

Terms: Deployed Resource, `madeBy`, Stack, `provisionedFor`, Cloud Account; cost store (tool).

- **Estate returns.** The Deployed Resources `madeBy` Stacks provisioned for prod or one of its
  Instances, by provider id, with what each Stack is for; those made by Stacks provisioned for the
  Core Infrastructure prod's Instances run on, as shared; the Cloud Accounts billed, for charges
  that belong to no resource.
- **Last mile.** Sum the rows those provider ids match and sort; report shared Core
  Infrastructure cost as shared.
- **Same for everyone.** Provider ids and what each Stack is provisioned for are pinned. How
  shared cost is split is decided downstream of the estate, so the estate's answer is the exact
  cost of what is provisioned for prod plus the shared cost beside it, never a silent split.

### What does a service cost across every environment?

Terms: Deployed Resource, `madeBy`, Stack, `provisionedFor`; `instantiatedFrom`; cost store
(tool).

- **Estate returns.** The climb by software: Deployed Resource, `madeBy` its Stack,
  `provisionedFor` Instance, `instantiatedFrom` Service, `memberOf` Application; a resource made by
  a Stack provisioned for the Application joins the climb at the Application.
- **Last mile.** Sum along that climb.
- **Same for everyone.** The question names which climb it takes, by place or by software.
  They agree for a service in one Application and disagree, correctly, for a shared one.

### Show me the resources whose cost went up the most in the last 30 days.

Terms: Deployed Resource, `madeBy`, `declaredAs`; cost store (tool).

- **Estate returns.** Every Deployed Resource by provider id, with the Stack it is `madeBy` and
  what that Stack is provisioned for, and the Declared Resource it is `declaredAs`.
- **Last mile.** Two periods from the cost store, diff, rank, climb through what each is
  provisioned for.
- **Same for everyone.** Rows land by provider id, the same string the cost store carries. A
  Deployed Resource `madeBy` no Stack is spend no Stack the estate knows made, never "other".

### What is deployed that no declaration accounts for, and what does it cost?

Terms: Deployed Resource, `declaredAs`, `madeBy`, `within`, Cloud Account; cost store (tool).

- **Estate returns.** Every Deployed Resource with no current `declaredAs`, by provider id, with
  the source that reported it and as of when, and the Cloud Account it is `within`, in two lists:
  those `madeBy` a Stack, whose declaration the scan has not read, with that Stack; and those
  `madeBy` no Stack, reported only by the provider, such as in its billing export. Also the sources
  the scan read, so a resource whose declaration sits somewhere the scan never read is told apart
  from one nothing the scan read declares.
- **Last mile.** Sum each one's rows from the cost store by provider id.
- **Same for everyone.** The set is a query over the graph, never a search of the cloud, and each
  member cites what reported it. Whether it was built by hand, imported, or declared somewhere
  unread is said by what the scan read, not guessed. A resource in the first list still climbs
  through its Stack; one in the second has its cost on its Cloud Account.

### What spend could a change to this declaration affect?

Terms: Declared Resource, `appliedIn`, Stack, `declaredAs`, Deployed Resource; git diff and cost
store (tool).

- **Estate returns.** For each Declared Resource whose cited lines a change touches, and each
  module call whose cited source is a directory the change touches: its Stack, and the Deployed
  Resources `declaredAs` it by provider id, as of the Stack's last read record. For a Stack whose
  record has not been read, the Stack alone, and that it is unread.
- **Last mile.** Diff the change for the files it touches; sum each touched Deployed Resource's
  recent rows from the cost store. A block the change adds is new spend of unknown size.
- **Same for everyone.** The declarations a change touches are found by citation and by a module
  call's source, never by evaluating the code, and what they made is what their Stack's record
  reports. Whether the change updates or replaces each one is a plan's answer, not the estate's.

## Capacity and dependencies

### Can I upgrade my EKS clusters from 1.28 to 1.32 without issues? Which pods need upgrading?

Terms: Core Infrastructure, Declared Resource address, `declaredAs`, `runsOn`; file reads (tool).

- **Estate returns.** Each cluster, a Deployed Resource with the declared address it is `declaredAs`
  and the Core Infrastructure its Stack is provisioned for; every Instance that `runsOn` it or a
  resource `within` it; each Instance's deploy evidence pointing at its manifests.
- **Last mile.** Read the declared version at the commit; read each manifest for APIs removed
  by 1.32 against the model's own knowledge.
- **Same for everyone.** The set of manifests is the estate's. The version is a pinned read at
  the declared address, not a stored value.

### Can I scale a service from one pod to two without issues?

Terms: `connectsTo`; `deploys`; manifest reads (tool).

- **Estate returns.** The Instance, its manifest path, what it `connectsTo`, and what connects
  to it.
- **Last mile.** Read the manifest for state, sessions, leader election; check dependencies
  for connection limits.
- **Same for everyone.** What a dependency means at runtime is the model's reading of the
  manifest the edge cites.

### Which workloads depend on the Redis cluster, and what happens if it is restarted?

Terms: `connectsTo`, Declared Resource, Deployed Resource, `declaredAs`; manifest reads (tool).

- **Estate returns.** The Redis Declared Resource and the Deployed Resources `declaredAs` it;
  everything that `connectsTo` any of them; their Instances and Environments.
- **Last mile.** One walk for "which". The model reasons about restart behavior from the
  manifests.
- **Same for everyone.** Dependencies are evidence-cited from configuration, never inferred
  from a name.

### Which workloads lose their route out if this NAT gateway is removed?

Terms: Deployed Resource, `declaredAs`, `connectsTo`, `runsOn`; route reads (tool).

- **Estate returns.** The NAT gateway, a Deployed Resource `declaredAs` the network module call that
  declares it; the Deployed Resources joined to it by `connectsTo` in either direction, its route
  tables, routes, and subnets, and those joined to them in turn, as candidates; the clusters and
  machines among them, the Declared Resources they are `declaredAs`, and the Instances that `runsOn`
  them.
- **Last mile.** One read of the cited routes, for which of those candidates route through this
  gateway rather than merely sharing a network with it; routes the provider propagates from
  elsewhere are a query to the provider.
- **Same for everyone.** The one NAT gateway is its own entity, not a module call that declares
  three of them, so the walk starts from the same resource for everyone. A route is read where it
  is cited, never computed into an effective path.

### Which credential on this workstation do I activate to operate this, and with which tool?

Asked of prod's state bucket, a function, prod's cluster, or a workload in that cluster.

Terms: Declared Resource, Deployed Resource, Deployed Instance, `runsOn`, `within`,
Cloud Account, Workstation Identity, `actsOn`, `assumes`, Identity, `accessedAs`, `usedIn`.

- **Estate returns.** The thing to operate, or for a Deployed Instance the resource it `runsOn`, and
  the chain of what it is `within` up to its Cloud Account; each Workstation Identity on this
  workstation that `actsOn` one of them, nearest first, with what activates it, and the Identity it
  `assumes` where it assumes one; and the Identities the thing's Environment is `accessedAs`, with
  each credential name and the Cloud Account it is `usedIn`. Asked of an Environment, the same for
  each resource of a Stack `provisionedFor` it and each Deployed Instance `inScope` of it, so that
  an Environment spanning accounts, clouds, and tools gets a credential per thing, not one for all.
- **Last mile.** None: activate the first credential and, where it acts on several accounts or
  clusters, point it at the one the walk matched, never at its stored default. Where several act on
  the same thing, one that `assumes` an Identity the Environment is `accessedAs` is the team's
  agreed one. Whether what it acts as holds a right there is the provider's answer, given when it is
  used. Where none acts on the thing, the local profile or context named as the Access's credential
  name is a candidate: one read of its own configuration says what it acts on and assumes.
- **Same for everyone.** The thing, its `within` chain, the Identities, and the accounts are read
  from the repositories at a commit and are the same for every reader. Which credentials act on them
  differs by workstation and is held only there: no graph that leaves a workstation carries a
  credential, and a sign-in as the practitioner's own user account is reached by what it acts on,
  never through an Identity for the person.

### Which account does each of prod's credentials sign in to, and what can it do there?

Terms: Environment, Identity, `accessedAs`, `usedIn`, `within`, Cloud Account; a local credential
and the provider's reads (tool).

- **Estate returns.** Each Identity prod is `accessedAs`, with the credential name and the Cloud
  Account each Access is `usedIn`, and the Cloud Account each Identity is `within`, each cited to
  the line it is read from, pinned to a commit.
- **Last mile.** Sign in with the local credential that maps to one, and ask the provider what it
  can do in that account now.
- **Same for everyone.** The accounts are read from the repositories at a commit, and an Identity
  used in two accounts is two Accesses, so no reader guesses which account a credential is for.
  What a credential grants is the provider's, read live, never a value the estate holds.

### If this state bucket is exposed, which Stacks' records does it expose?

Asked of a bucket, a hosted state service, or any holder of a record.

Terms: Stack, `recordedIn`, `provisionedFor`, Declared Resource, `appliedIn`, `readsSecretsFrom`.

- **Estate returns.** Every Stack `recordedIn` the holder, with its location there and what it is
  `provisionedFor`; and, for each, its Declared Resources, including those a secret is read from
  (`readsSecretsFrom`), whose values its record may hold.
- **Last mile.** Read the holder's access policy for who can read it.
- **Same for everyone.** The set is a walk over cited `recordedIn`, never a listing of the holder.
  A Stack whose record location is unread is not in the set, and the answer says how many Stacks
  have no `recordedIn`, so an empty answer is not read as "nothing exposed".

### If this repository is compromised, what can it reach?

Terms: Pipeline; Identity, Declared Resource, `trusts`, `resolvedFrom`, `within`; policy reads
(tool).

- **Estate returns.** The repository's Pipelines, and every declared role or Identity that `trusts`
  one of them or anything already reached, where at a role whose declaration stands for one
  principal the walk continues from both the declaration and the Identity `resolvedFrom` it, so that
  a role whose policy names the Identity rather than the declaration is still reached, and where one
  declaration stands for several principals it continues only from the Identity reached, which is
  what a policy naming one of those principals `trusts`; and the Cloud Account or cluster each is
  `within`, each cited to its trust policy.
- **Last mile.** Read each role's cited policy for what it permits.
- **Same for everyone.** The set of roles is a walk over declared trust, never a search across
  the repositories that declare roles.

### Which pipelines act in this account, and as what?

Terms: Pipeline, Identity, `runsAs`, `within`, Cloud Account; policy reads (tool).

- **Estate returns.** The Identities `within` the account, each Pipeline that `runsAs` one with
  the job that does, and the line each is read from, pinned to a commit.
- **Last mile.** Read each Identity's cited policy for what it permits.
- **Same for everyone.** Which job acts as which role is read from its definition at a commit,
  never from a run log or an audit trail, which are live and the provider's. A job whose role
  names a variable no cited file sets is not in the answer, and the answer does not claim it acts
  nowhere: it says that role is unread.

### Where is this identity declared, and what applies its declaration?

Terms: Identity, `resolvedFrom`, Declared Resource, `declaredIn`, `appliedIn`, `provisionedFor`,
Pipeline, `deploys`.

- **Estate returns.** The Declared Resource the Identity is `resolvedFrom`, with the line that
  declares it, pinned to a commit; the Repository that resource is `declaredIn`; what the Stack it
  is `appliedIn` is `provisionedFor`; and the Pipeline and job that `deploys` that. For an Identity
  with no `resolvedFrom`, no declaration, and the answer says so.
- **Last mile.** None for where. One read of the cited declaration for how it is configured.
- **Same for everyone.** The declaration is joined by the provider's identifier, never by a
  matching name, and the Repository and what it is provisioned for are the Declared Resource's and
  its Stack's.

### Which declared roles are unused in this estate?

Terms: Declared Resource, Identity, `resolvedFrom`, `runsAs`, `accessedAs`, `assumes`.

- **Estate returns.** For each source kind whose declared address names the resource's type, the
  Declared Resources whose address is a role's or a service account's, in two lists. First, those
  an Identity is `resolvedFrom` that no workload or pipeline `runsAs` and no Environment is
  `accessedAs`. Second, those no Identity is `resolvedFrom`, reported as unresolved, not as unused:
  the identifier may be unread, or what acts as the role may be. Each comes with its declaring line
  and what it is provisioned for. Declarations of a source kind whose address does not name the
  type are named as
  not classified.
- **Last mile.** For the first list, one query to the provider for whether the principal was used,
  by the Identity's identifier. None for the second, which has no identifier to query by.
- **Same for everyone.** Both lists are relative to the sources the estate has read, which the
  answer names, so no reader takes "nothing read acts as it" for "nothing uses it".

## Network placement

Network questions use the walks the specification defines under Networks: placement, from an
Instance through the resource it `runsOn` to a subnet and the network it is `within`; and
attachment, from a network to the connectors, exits, and entries joined to it. Every walk follows
`declaredAs` both ways.

### Which networks does `checkout` in prod run in?

Terms: `runsOn`, `connectsTo`, `within`, `networkRole`, `declaredAs`.

- **Estate returns.** The Instance; the resource it `runsOn`; the subnets that resource `connectsTo`
  and the network each is `within`, or the network it `connectsTo` directly; each step with its
  citation.
- **Last mile.** None.
- **Same for everyone.** Placement is a walk over cited references that ends at resources whose
  role is `network`, never a guess from a name or an address range.

### Which Deployed Instances run in this network?

Terms: `within`, `connectsTo`, `runsOn`, `networkRole`, `inScope`.

- **Estate returns.** The subnets `within` the network; the resources that `connectsTo` them or the
  network itself; the Instances that `runsOn` those resources, each with its Scope.
- **Last mile.** None for what is declared. What is running in the network now is a query to the
  provider.
- **Same for everyone.** It is the placement walk read backwards, so the two directions agree.

### Which networks are prod's own, and which hold Instances of more than one Environment?

Terms: `networkRole`, `appliedIn`, `madeBy`, `provisionedFor`, `inScope`; the placement walk.

- **Estate returns.** The networks of Stacks `provisionedFor` prod, through `appliedIn` for those
  declared and `madeBy` for those a record reports; for each network prod's Instances are placed
  in, what its Stack is provisioned for, and the Scopes of every Instance placed in it.
- **Last mile.** None.
- **Same for everyone.** What it is provisioned for is read from what applies its Stack and use
  from placement, and the two are reported apart. A Core Infrastructure network only prod uses is
  not shared; an Environment's network that another Environment's Instances are placed in is use
  across Environments, a gap worth surfacing.

### Which account and region is this network in?

Terms: `within`, Cloud Account, `provider`, `region`, `declaredAs`.

- **Estate returns.** The network; the Cloud Account it is `within`, directly or through
  `declaredAs`, with that account's `provider`, which is the cloud; its `region` as the provider
  writes it.
- **Last mile.** None. Where no region is recorded, the answer says so, and it is one read of the
  cited declaration or one query to the provider by provider id.
- **Same for everyone.** The region is copied verbatim from a source, never read from a name or a
  provider id.

## Network connectivity

### Which networks is this network directly connected to, and through what?

Terms: `networkRole`, `connectsTo`, `within`, `declaredAs`; one read per connector (tool).

- **Estate returns.** The connectors attached to the network; the connectors chained to them; the
  networks at the other end of each chain; each connector with its declared address or provider id
  and its citation.
- **Last mile.** Whether each connector is a peering, a transit attachment, a tunnel, or a dedicated
  link: one read of its cited declaration.
- **Same for everyone.** Connectors are picked out by role, so a workload that reaches a database in
  another network is never counted as a connection between networks.

### Is network A connected to network B, and through which connectors?

Terms: `networkRole`, `connectsTo`, `within`, `declaredAs`; route reads and the provider (tool).

- **Estate returns.** Every chain of connectors that joins A and B without passing through a third
  network; apart from them, the paths that pass through a third network, as candidates.
- **Last mile.** None for "connected". Whether traffic takes a chain, or passes on through a third
  network, is a read of the cited routes, and routes the provider propagates are a query to it.
- **Same for everyone.** "Connected" means joined by cited references. Effective reachability is
  never stored, so the estate's answer is the same for everyone and never claims that traffic flows.

### Which networks are connected to on-premises, and through which hybrid connector?

Terms: `networkRole`, `connectsTo`, External System, `provider`.

- **Estate returns.** Every chain of connectors that ends at an External System whose provider is
  `on-premises`, and the networks attached to it; apart from them, every connector whose chain ends
  only at another External System, such as an interconnection fabric.
- **Last mile.** None. For a link that ends at a fabric, what is beyond the fabric is outside the
  estate, and the answer says the link reaches a fabric.
- **Same for everyone.** The far side is an External System on a stable key, its address where it
  has one and its provider where it has none, its provider recorded as stated or confirmed and
  never guessed from an address range.

### Which networks are connected to the internet, and through which exit?

Terms: `networkRole`, `connectsTo`, `within`; route reads (tool).

- **Estate returns.** Each network's attached resources whose role is `exit`, with their citations.
- **Last mile.** Which subnets route through which exit: one read of the cited routes.
- **Same for everyone.** An exit is a resource cited where it is declared or reported, never
  inferred from a subnet's name.

### Which networks accept connections from the internet, and through which entry?

Terms: `networkRole`, `connectsTo`, `within`, `runsOn`; rule reads (tool).

- **Estate returns.** Each network's attached resources whose role is `entry`; what each
  `connectsTo` behind it, and the Instances that `runsOn` those resources; the network's exits,
  which an entry may depend on.
- **Last mile.** Whether the cited security rules admit the traffic: one read of each. A machine
  given a public address by a setting on its subnet, rather than by a resource of its own, is found
  by one read of each cited subnet declaration in the network.
- **Same for everyone.** An entry is recorded where its declaration makes it internet-facing, cited,
  so the set of ways in does not depend on who searched for them.

### Which connectors are hubs?

Terms: `networkRole`, `connectsTo`, `within`.

- **Estate returns.** Every connector, with the number of networks attached to it directly or
  through the connectors chained to it.
- **Last mile.** None. How many makes a hub is the asker's threshold.
- **Same for everyone.** The count is over cited attachments; no threshold is stored on the
  estate's behalf.

### What leaves the cloud over this dedicated link, and what is on the other side?

Terms: Declared Resource, Deployed Resource, `declaredAs`, `connectsTo`, `within`, External
System, `provider`, `networkRole`, `runsOn`; route reads and the provider (tool).

- **Estate returns.** The link, a Deployed Resource `within` its Cloud Account; the External System
  it `connectsTo` on its far side, and who runs it; the gateways and networks joined to the link by
  `connectsTo` in either direction, and those joined to them in turn, as candidates; the clusters
  and machines among them, the Declared Resources they are `declaredAs`, and the Instances that
  `runsOn` them.
- **Last mile.** One read of the cited routes, for which candidates route over the link; routes
  learned over the link from its far side are a query to the provider.
- **Same for everyone.** Every link that lands on the same far side reaches the same External
  System, so the walk ends at one node for everyone. What crosses the link at runtime is the
  tool's.

### Which networks in different accounts or clouds are connected, and through what?

Terms: Declared Resource, Deployed Resource, `declaredAs`, `connectsTo`, `within`, Cloud Account,
External System, `networkRole`.

- **Estate returns.** The resources whose role is `network`, each `within` its Cloud Account; the
  connectors attached to them, including those whose references reach a network in another account
  or cloud directly; and every External System that resources in more than one account or cloud
  `connectsTo`, each a place where those networks meet. A Declared Resource and the Deployed
  Resources `declaredAs` it are walked as one.
- **Last mile.** None for which networks are connected and through what. Whether traffic between
  two of them takes a given path is a separate question, answered from the routes each side cites.
- **Same for everyone.** The paths are walks over declared and reported references. Two clouds are
  connected only where one side's references reach the other directly or both reach the same
  External System, never by a guess from names or regions.

### How much traffic crossed this link or gateway last week?

Terms: `observedBy` and its identifiers, Deployed Resource, `madeBy`, `provisionedFor`; the
observing tool (tool).

- **Estate returns.** The link or gateway, a Deployed Resource; the tool it is `observedBy` and the
  identifiers the tool knows it by, as the tool spells them; what it is for, through `madeBy` and
  `provisionedFor`.
- **Last mile.** One query to the tool with those identifiers.
- **Same for everyone.** The identifiers are the same strings for everyone, and the estate never
  holds a traffic volume, only the join to the tool that measures it.

## Cross-boundary dependencies

### Does `checkout`'s connection to `user-svc` cross a network, account, region, zone, or cloud?

Terms: `connectsTo`, `within`, Cloud Account, `provider`, `region`, `zone`, `accountZone`,
`networkRole`; the placement walk; route reads and the provider (tool).

- **Estate returns.** The `connectsTo` between the two Instances; the placement of each, and of a
  target that is a Declared or Deployed Resource placed the same way; each side's network, Cloud
  Account and its `provider`, `region`, and `zone` or `accountZone`; the chains of connectors that
  join the two networks.
- **Last mile.** Which chain the traffic takes: one read of the cited routes. Two `accountZone`
  values in different accounts are compared by one query per account for the stable identifiers
  of its zone names.
- **Same for everyone.** Each boundary is a comparison of recorded values: the cloud is the
  provider of the Cloud Account, a region or zone is crossed only where the values on the two sides
  share none, and zones are compared only in a form that means the same thing on both sides.

### If the `hub` connector is removed, which Instances lose a connection, and to what?

Terms: `networkRole`, `connectsTo`, `within`; the placement walk; route reads (tool).

- **Estate returns.** The networks joined through `hub`; every `connectsTo` from an Instance placed
  in one of them to a target placed in another; for each, the other chains of connectors that join
  the same two networks without passing through `hub`.
- **Last mile.** For a pair with another chain, whether its routes would take it: one read of the
  cited routes. A pair with none loses its connection as far as the estate records.
- **Same for everyone.** The pairs are a walk over cited references, and no effective route is
  computed on the estate's behalf.

### Which services depend on on-premises systems, and through which hybrid connector?

Terms: `connectsTo`, External System, `provider`, `instantiatedFrom`; the placement walk; route
reads (tool).

- **Estate returns.** The Instances that `connectsTo` an External System whose provider is
  `on-premises`, each with its Service; the hybrid connectors attached to each Instance's networks.
- **Last mile.** Which of those connectors carries a dependency: one read of the cited routes for
  the system's address.
- **Same for everyone.** The dependency is read from the Instance's configuration, and the system
  is on-premises by its provider, as stated or confirmed, the same for every reader that records
  it.

## Network provenance and confirmation

### Which declaration declares this network or connector, and which pipeline deploys it?

Terms: `declaredAs`, `declaredIn`, `appliedIn`, `provisionedFor`, `deploys`.

- **Estate returns.** The Declared Resource it is, or is `declaredAs`, with its Repository, address,
  and applied configuration; what its Stack is `provisionedFor`; the Pipeline and job that `deploys`
  that.
- **Last mile.** None.
- **Same for everyone.** The Pipeline is reached through what its Stack is provisioned for, never a
  search for which job applies a directory.

### Which agent recorded this network fact, and is it older than its declaration's last change?

Terms: `prov:wasDerivedFrom`, `prov:wasGeneratedBy`, `prov:wasAttributedTo`,
`prov:generatedAtTime`; git history (tool).

- **Estate returns.** The fact's citation, pinned to a commit, or for a fact a provider reported,
  the report's as-of; the scan that generated it; the agent it is attributed to where an agent
  confirmed it; when it was generated.
- **Last mile.** One query to the git host for commits to the cited path since the pinned commit.
- **Same for everyone.** The answer names an agent, never a person, and the pinned commit is the
  same for every reader.

### Which networks and connectors are Core Infrastructure's rather than one Environment's?

Terms: `networkRole`, `appliedIn`, `madeBy`, `provisionedFor`.

- **Estate returns.** Each resource whose role is `network` or `connector`, with what its Stack is
  `provisionedFor`, through `appliedIn` for one declared and `madeBy` for one a record reports: an
  Environment, a Core Infrastructure, an Application, or a Deployed Instance; and those `madeBy` no
  Stack, which are for nothing.
- **Last mile.** None.
- **Same for everyone.** What it is for is read from what applies its Stack. One no Stack made is
  listed as a gap, never counted as shared.

## Network migration

### If `checkout` moves network, what needs a new connection, and which connectors does it leave?

Terms: `connectsTo`, `networkRole`, `within`; the placement walk.

- **Estate returns.** What `checkout`'s Instance `connectsTo`, and the network each target is placed
  in; the chains of connectors between its current network and each target's network; the chains
  between the network it would move to and each target's network.
- **Last mile.** None for which. Whether an existing chain would carry the traffic is a read of the
  cited routes.
- **Same for everyone.** A move is a question over the graph as it stands, and no future state is
  stored. The network it would move to is one the estate holds: for a move to a network not yet
  declared, every dependency outside it needs a connection, and the answer says so.

### Which connectors would carry no dependency after that move?

Terms: `connectsTo`, `networkRole`; the placement walk.

- **Estate returns.** Every connector in the chains `checkout` would stop using, with every other
  `connectsTo` between Instances and targets placed in the networks it joins.
- **Last mile.** None.
- **Same for everyone.** A connector with no other dependency across it is a count over cited
  references; what crosses it at runtime is a query to the tool that observes it.

## Network gaps

### Which Deployed Instances have no recorded network placement?

Terms: `runsOn`, `connectsTo`, `within`, `networkRole`; the sources a scan read.

- **Estate returns.** Every Instance with no placement path; for each, the resource it `runsOn`,
  if any, with its citation; the sources the scan read.
- **Last mile.** Whether each resource attaches to a network at all: one read of its cited
  declaration.
- **Same for everyone.** "Attaches to no network" and "not recorded" are told apart by what was
  read, never assumed.

### Which connectors are reported deployed but declared nowhere?

Terms: Deployed Resource, `networkRole`, `declaredAs`, `within`, Cloud Account; cost store (tool).

- **Estate returns.** Every Deployed Resource whose role is `connector`, `exit`, or `entry` and that
  has no current `declaredAs`, by provider id, with the source that reported it, as of when, and the
  Cloud Account it is `within`.
- **Last mile.** None for what a source reported. A cost row that matches no Deployed Resource is
  from something no source the estate read reported; whether it is a connector is the row's own
  type, read in the cost store.
- **Same for everyone.** The set is a query over the graph, never a search of the cloud.

## Backup and recovery

Copy questions walk `copiedTo`, following `declaredAs` both ways, and filter by the Copy's
`copyKind`. Which of the resources they reach hold data is a read of each one's cited declaration:
the estate records copies, not which resources are data stores. A resource with no copy recorded
is reported apart, as keeping none in the repositories the estate read, or not read
(specification, section 8).

### If prod's data is deleted or corrupted, which copies survive it, and where are they?

Terms: `copiedTo`, `copyKind`, `copyRegion`, `region`, `within`, `provisionedFor`, `connectsTo`;
declaration reads (tool).

- **Estate returns.** Prod's Instances, such as a database deployed from a chart; the resources of
  Stacks `provisionedFor` prod or one of its Instances, and those prod's Instances `connectsTo`;
  for each, every holder it is `copiedTo` with `copyKind` `backup`, with the holder's Cloud Account
  and region, the Copy's `copyRegion` and `configuredBy`, each with its citation; the Instances and
  resources with no backup recorded, each as read or not read.
- **Last mile.** Which of the Instances and resources with no backup hold data: one read of each
  one's cited declaration. How long a backup is kept, and whether it outlives the deletion of the
  resource itself, as copies a provider keeps for a resource may not, is one read of the declaration
  that configures it.
- **Same for everyone.** A replica is never counted as surviving a deletion, because the kind is
  read from the declaration that makes the copy and is on the relation, not inferred from a name
  such as `-backup`.

### If this account or region is lost, where else does prod's data exist?

Terms: `copiedTo`, `copyKind`, `copyRegion`, `region`, `within`; Cloud Account.

- **Estate returns.** Prod's resources `within` the account or in the region, through `declaredAs`,
  and prod's Instances placed there, through the resource each `runsOn`; for each, every holder it
  is `copiedTo` of either kind, with each of the copy's recorded locations, classed one by one as
  inside the lost account or region or outside it: its holder's account, and its Copy's `copyRegion`
  values, or the holder's own `region` where the holder is not the source, because a holder that
  keeps its own copies is placed where the source is, not where its copies are; an Instance holder's
  account and region are those of the resource it `runsOn`; so a copy with a location on each side
  is listed on both; each resource's other `region` values; the copies whose location is not
  recorded.
- **Last mile.** None for which copies have a location outside. Whether a resource placed in
  several regions keeps a complete copy in each, rather than dividing its data between them, is
  one read of its cited declaration; its placements are never read as survival on their own. A
  copy whose region is not recorded is one read of its configuring declaration, and where that
  names none, the provider's default location is a question to the provider.
- **Same for everyone.** Inside and outside are `within` and the region overlap rule over values
  copied verbatim; a copy the provider keeps for a resource is held by that resource, so it is never
  read as outside an account it is lost with.

### If `orders-db`'s region fails, where is its replica, and what connects to the primary today?

Terms: `copiedTo`, `copyKind`, `region`, `connectsTo`, `inScope`.

- **Estate returns.** `orders-db` and its Deployed Resources; every holder it is `copiedTo` with
  `copyKind` `replica`, with its region and Cloud Account, an Instance holder's through the resource
  it `runsOn`; every Instance and resource that `connectsTo` `orders-db`, with its Scope and its own
  region, an Instance's through the resource it `runsOn`.
- **Last mile.** How failover promotes the replica and repoints its clients: one read of the cited
  declarations and of the connection configuration each `connectsTo` cites.
- **Same for everyone.** The replica is the one the declaration names, and the clients are the
  cited connections, never a guess from a hostname that looks regional.

### How is `orders-db` restored, and when did its restore last succeed?

Terms: `copiedTo`, `restoresFrom`, `restoresCopyOf`, Pipeline, `job`; CI runs (tool).

- **Estate returns.** Every holder `orders-db` is `copiedTo`; every Pipeline, with its job, and
  every resource or Instance that `restoresFrom` each holder, with its definition path or
  declaration pinned to a commit: those whose Restore `restoresCopyOf` `orders-db`, those that
  name only other sources left out, and those that name none listed as candidates, because the
  holder keeps copies of more than `orders-db`; and every job whose Restore `restoresCopyOf`
  `orders-db` at a holder with no recorded copy of it, with that copy marked not recorded.
- **Last mile.** One query to the CI system, or the provider for a scheduled job declared as a
  resource, for the latest run of that job and whether it passed.
- **Same for everyone.** The job is the one whose cited definition restores from the holder, and
  the run is the CI system's, queried by the pipeline and job, never a recollection.

### Which of prod's backups have no recorded restore job, and which jobs are tests?

Terms: `copiedTo`, `copyKind`, `restoresFrom`, `restoredBy`, `restoresCopyOf`.

- **Estate returns.** Every backup of one of prod's Instances or resources, a holder it is
  `copiedTo` with `copyKind` `backup`, with what `restoresFrom` that holder, each job with its
  definition pinned to a commit and the sources its Restore `restoresCopyOf`, in three lists:
  backups a job names as restoring, backups whose holder a job restores from without naming its
  sources, which are candidates, and backups no job restores, counting a job that names only other
  sources as not restoring this one; the repositories the estate read, each at its commit.
- **Last mile.** None for which backups have no restore job. A candidate is settled by one read of
  the job's cited definition, and whether each job is a scheduled test or a recovery run only on
  demand is the same read, because the estate does not tell them apart.
- **Same for everyone.** "No restore job" means none in the repositories the estate read, each
  pinned to a commit, so two readers draw the same boundary; a job in a repository the estate has
  not read is outside it, and the answer says so.

## Retiring infrastructure

### What pushes to and pulls from this registry?

Terms: `deliversTo`, `pullsFrom`, `connectsTo`; `within`.

- **Estate returns.** The registry, a managed Declared Resource or the Deployed Instance serving a
  self-hosted one, and its image repositories `within` it; every Pipeline that `deliversTo` them
  with its job; every Deployed Instance that `pullsFrom` them with its image reference and pull
  secret name; everything that `connectsTo` the registry's hostname.
- **Last mile.** None for what is declared. Whether anything pulled recently is a query to the
  registry, and a workload whose image is cached on its node may not have pulled for weeks.
- **Same for everyone.** The set is a walk over declared references, never a search for the
  hostname across repositories.

### What runs on this cluster, including what the platform installs?

Terms: `runsOn`, `inScope`, Core Infrastructure; `instantiatedFrom`.

- **Estate returns.** Every Deployed Instance that `runsOn` the cluster or a resource `within` it,
  each with its Scope: an Application's Environment, or the Core Infrastructure whose declaration
  installs it, such as an ingress controller or a CI runner; each Instance's Service.
- **Last mile.** None for what is declared. What is running now is a query to the cluster.
- **Same for everyone.** Platform software has a Scope like any other, so it is never left out
  for lacking an Application.

### What breaks if this cluster is deleted?

Terms: `connectsTo`, `provisionedFor`, `trusts`, `resolvedFrom`, `runsOn`; Deployed Resource,
`declaredAs`.

- **Estate returns.** The Instances that `runsOn` it or a resource `within` it; what it
  `connectsTo`, its subnets and security groups, and whatever else `connectsTo` those; the Declared
  Resources applied in the same Stack, which share its declaration; every declared role or Identity
  that `trusts` its OIDC provider, and each Identity `resolvedFrom` one of those roles; the Deployed
  Resources `declaredAs` each, with their as-of; the Core Infrastructure its Stack is provisioned
  for, the Pipeline job that `deploys` it, and the commit its declaration was read at.
- **Last mile.** Read the cited declarations for what a shared resource would lose; whether each
  still exists is a query to the cloud. Before any plan or destroy from the declaring job, compare
  the declaration at its commit with the live resource: a resource changed from somewhere else,
  such as a cluster upgraded past the version its declaration names, makes that job's plan
  destructive or failing.
- **Same for everyone.** Shared use is read from references in declarations, never inferred from
  names, and anything not declared is a gap rather than "unaffected".

## Adding questions

Add them the way they come, without thinking. The ones that arrive without thinking are the ones
a practitioner asks every day. Each new question is written in the three parts above before any
term is added for it; a question that needs a term the ontology lacks is how a term gets
proposed.
