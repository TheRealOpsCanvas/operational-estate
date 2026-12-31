# Operational Estate

**Status:** draft. Every term in this document is `draft`.
**Prefix:** `estate:` **Namespace:** `https://w3id.org/operational-estate#` (reserved)
**Built on:** RDF 1.2, full conformance, whose concrete syntaxes are not yet W3C Recommendations

## 1. Scope

An organization's **software estate** is what it builds, where that software is placed, what
exists in the cloud to run it, who owns it, how it is delivered, and how to reach it. Operational
Estate is a vocabulary for that estate: a set of classes and relations, the keys that identify each
thing, and the constraints a correct estate satisfies.

It describes the problem, not any tool. That a Terraform file declares a role as a resource, or
that one program reads two kinds of thing, does not make them one class. How an implementation
stores, discovers, or serves an estate is outside this specification.

An **estate graph** is a set of facts about one estate, each attributed to whoever asserted it.
Its facts are about **entities**, the things section 4 defines, each identified by a key, and the
relations between them.
The graph describes what has been confirmed: candidates not yet confirmed are not in it.

## 2. Principles

**One word, one class.** Every overloaded word resolves to exactly one class. Each definition says
what the term is and what it is not, and the shorthand practitioners use is declared as an alias
(`skos:altLabel`).

**Connections, not interpretations.** The estate holds identity, containment, and relations between
things, each with evidence citing where it was read. It does not hold a reading of a file's
contents, such as whether a CI job is manual, because a reader handed the file reads that in one
step, and a stored reading is a verdict true only at one reading of a file nothing re-checks. A
property belongs in the model only if it could not be rebuilt from one file the estate already
points at, or it is a value copied verbatim from a pinned file, such as the version a deploy
writes: a copy at a pinned commit is never stale, and it outlives the commit if that is lost.

**For anything live, the join and not the value.** The last error, the current cost, what is
running now: the estate holds which tool, which identifier, and as of when, and the tool holds the
value. The version declared in an environment is a declared value, not a live one: the estate holds
it with the path, the field, and the commit it was read at, and what is running is the tool's.

**Every pointer is a citation pinned to a commit.** "Read `values-prod.yaml`" gives different
answers on different days; "read it at `abc123`, field `imageTag`" gives one, and the as-of says how
old it is. A pin is taken from a repository's default branch or a tag, the history everyone shares,
never from a branch only one checkout has. A commit that later becomes unreachable, through a
rewritten history, invalidates the facts pinned to it (section 8), and they are read again.

**The same answer for everyone.** The estate does not answer questions; it points a reader, often
an AI model, at the answer, so that different people asking the same thing get the same one. What
remains after the estate has answered is at most one bounded step: nothing, one read of a cited
file at a pinned commit, or one query to a tool by a pinned identifier. Never a search.

**Nothing about a person.** No individual appears in an estate graph, and no relation in this
vocabulary has a person as its subject or object. A fact is attributed to the agent that asserted
it; ownership is by Team; who is on a Team, and which person an agent acts for, are outside the
estate. A Workstation Identity is the one exception. It is in no graph that leaves the workstation
holding it, so what it holds may identify the practitioner at that workstation, such as a store path
under their home directory or the account a sign-in names: that is information only that
practitioner holds already. It is still a credential, not a person, and no Identity is a person even
there: a sign-in as the practitioner's own user account is reached by what it acts on, never through
an Identity for the person.

## 3. Groupings and roles

A grouping is a class only where a relation needs exactly that set of classes.

| Grouping | Members | Needed by |
|---|---|---|
| **Runtime** | Deployed Instance, Deployed Resource | domain of `copiedTo` |
| **Scope** | Environment, Core Infrastructure | range of `deployedInto` |

Scope is the named unit a Deployed Instance is deployed into: an Application's
Environment, or the Core Infrastructure a platform declares. Every other class sits directly under
`estate:Entity`.

**A role is not a class.** Where what a relation points at crosses classes, the relation carries the
role. What a workload reads secrets from may be a Deployed Instance (a self-hosted Vault), a
Deployed Resource (a cloud secrets manager), or an External System (a hosted secrets service), so
there is no Secret Store class: the secret stores in an estate are the targets of
`readsSecretsFrom`. An observability tool is the same, through `observedBy`, and so is a backup
store: the holders of copies in an estate are the targets of `copiedTo`. The part a resource plays
in a network is not a class either: it is the resource's `networkRole` (section 5, Networks).

## 4. Classes

### Application

A product or capability that delivers value to its users: its Environments, and the Components
deployed into them or applied for it. Not a single deployable, which is a Component, and not what it
runs on: its Deployed Instances run on Deployed Resources, which are for its own Environments, for
Core Infrastructure, for the Application itself, such as its DNS zone, or for one Deployed Instance,
such as its queue. An Application is a grouping and has no code of its own, so it is `implementedIn`
no Repository: it is named where it is composed and deployed, and the Repositories it comes from are
those of its Components.

Which Components an Application is made of is not stated on it. They are the union, each counted
once, of those its Environments' Instances are `instantiatedFrom`, those a State is `appliedFrom`
that lists a resource `provisionedFor` it, one of its Environments, or one of its Instances, and
those a Declared Resource `declaredFor` it or one of its Environments is `partOf`. A library that is
never deployed is part of no Application, because it would otherwise be part of several; the
libraries an Application uses are found by following `requires`. Shared infrastructure code, which
is for a Core Infrastructure, is part of none.

### Component

A unit of code a Repository in the estate holds, that is built, applied, or used by other
Components. `checkout` is one Component however many Environments it runs in, a library is one
though it never runs, and a root is one however many targets it is applied for.

A Component has a kind, its `sourceKind`: `code` for software that is built, and otherwise the tool
that reads its path, one of `terraform`, `cloudformation`, `cdk`, `pulumi`, `kubernetes`, or `helm`.
A root, a module, a chart, and a directory of Kubernetes manifests a tool applies are each a
Component. What one path holds for one kind is one Component, so software and a root in one
directory are two, and two programs built from one path are one.

The kind says what a Component can have. Only a `code` Component is built. Only a Component of
another kind has Declared Resources, and only one of kind `terraform`, `cloudformation`, `cdk`, or
`pulumi` has States. A Deployed Instance is `instantiatedFrom` Components of kind `code`,
`kubernetes`, and `helm` only.

It carries its `name`, the `componentPath` it is at, and the `packageName` its own manifest
declares, where it declares one, by which uses of it in other Repositories are matched to it.

Not a running copy, which is a Deployed Instance. Not what applying it made, which is Deployed
Resources and Deployed Instances. Not a Repository, which may hold several, and not a Pipeline,
which builds or applies it. Not a values file or a variable file, which only sets what a Component
is applied with. Not code no Repository in the estate holds, such as a public database image, a
public chart, or a package from a public registry.

### Environment

A named set of runtime things belonging to one Application, as a practitioner means it: "shop prod"
across whatever clouds, accounts, and clusters it spans. Nothing structural defines it, and each
Application has its own, so shop dev and checkout dev are two Environments. An Environment does not
run; its Deployed Instances do.

Two things say a resource serves an Environment: it is `provisionedFor` the Environment, or the
Environment's Instances run on it. Connecting is not membership: a resource an Instance only
`connectsTo` is not the Environment's for that. A Deployed Instance deployed into it has the
Environment in its key; a file name, a pipeline stage, a tag, or an account name is the evidence for
which Environment that is, confirmed where that evidence is only a naming convention.

Its `environmentTier` says what kind of context it is, one of `production`, `staging`,
`development`, or `sandbox`, where an agent has confirmed it. It is never read from the
Environment's name: an Environment called `live` may be production and one called `prod-copy` may
not, and no file the estate points at states which. Discovery may propose a tier, and a proposal is
not in the graph until it is confirmed. A Core Infrastructure has none: one a production
Environment's Instances run on is reported as serving production, and its target name is never taken
as proof of it.

*Aliases:* "app-env", "the environment", "stage".

### Deployed Instance

Software somebody in the organization put somewhere to run: they choose what runs and roll out each
new version, whether they wrote it or it is public. What a provider supplies and runs is a Deployed
Resource. `checkout` on a cluster, a database run from a chart, and the code in a function are
Deployed Instances; the cluster, a managed database, and the function that code runs on are Deployed
Resources.

Each is one deployment into one Scope, in one place. The Scope is an Environment, or a Core
Infrastructure for software the platform installs, such as an ingress controller or a CI runner. The
place is what the deployment targets: a cluster, a machine, a function. `checkout` in prod on an
east cluster and on a west cluster is two Deployed Instances, because each has a version, a job that
deploys it, and connections of its own. Both are `deployedInto` the one prod, so what is in prod is
both.

It is `instantiatedFrom` each Component it is a deployment of, at most one of each kind: its
software, and the chart or manifests it was deployed with, where a Repository in the estate holds
them. One of software nobody in the estate builds, such as a public database image, has no `code`
Component, which is normal and not a gap: its image reference says what it is. Its deployed name
includes the Kubernetes namespace where it has one, so `cart/api` and `catalog/api` in one
Environment are two Instances.

It is the software itself, where the chart it came from is a recipe for one in every Environment and
the cluster it runs on holds many others. So it is what connections, copies, a declared version, and
a configuration belong to.

Not one replica, pod, or task, which change constantly and are the provider's to count. Not a
virtual machine, a managed database, or a managed data transfer, which are Deployed Resources.

### Core Infrastructure

One Repository's shared infrastructure for one target: everything the Repository applies for that
target and for no single Environment, Application, or Deployed Instance. The network, the cluster,
and the DNS that `infra-live` applies for `prod` are all for one Core Infrastructure. What is
applied once for everyone is for the Repository's Core Infrastructure with no target name.
Infrastructure code is shared where it is kept for no single Application, not where many
Environments use it today, so a cluster a platform team's code declares is Core Infrastructure's
while only dev uses it. That is decided for each Component and not for a whole Repository: in one
Repository, `platform/network` may be shared and `apps/shop/infra` be `shop`'s. Deployed Resources
are `provisionedFor` it, blocks are `declaredFor` it, and the Deployed Instances of the software it
installs are in it.

Not a place, and not the cluster or network provisioned for it, which are Deployed Resources. Not
labeled as production: its `targetName` proves nothing about what it serves. Shared infrastructure
split across two Repositories is two Core Infrastructures, and nothing in the estate joins them.

Its descriptive `name` may be unknown. Adding or changing it does not change its key.

*Aliases:* "landing zone".

### Declared Resource

One block of infrastructure code that declares a resource, as written: a database, a bucket, a load
balancer, a cluster, a function, a registry repository, a secret, a role or a service account. Every
block in a Repository is one, in a root or in a module, counted once however many targets it is
applied for and however many copies it makes, and a call to a module is a block too. It is `partOf`
the Component whose path holds it, and its source kind is that Component's. A Kubernetes manifest
object that causes a cloud resource, such as a load balancer, is one. It carries the `resourceType`
its declaration gives, copied exactly.

A program, as with CDK or Pulumi code, and a templated chart have no Declared Resources.

It answers where the code for a thing is and what a change to that code could touch. It may be
`declaredFor` an Application, one or more Environments, or a Core Infrastructure (see *What a
resource is for*), so what is declared for prod is known before anything is deployed. Not a
confirmation that anything exists: what was made of it is a Deployed Resource `declaredAs` it. It
has no cost and no owner of its own: the Team that maintains it is the owner of its Component. A
role or service account a repository declares is a Declared Resource; the principal something acts
as is an Identity `declaredAs` it.

### Deployed Resource

Something a provider supplies and runs, that has the provider's identifier and commonly a cost of
its own: a cluster, a virtual machine, a managed database, a bucket, a function, a load balancer.
Software the organization puts on one is a Deployed Instance, so a function is a Deployed Resource
and the code in it, which has a version and a Pipeline, is a Deployed Instance that `runsOn` it.

It is held as it is reported to exist, by a State or by the provider itself, such as in its billing
export, as of when it was reported. It carries the `resourceType` its source gives, copied exactly:
the estate has no categories of its own. A resource a practitioner adds by hand, such as a cluster
no State or provider has reported, is a Deployed Resource they confirmed, with no State and no
declaration until one is found.

It is `trackedBy` the State that lists it, where one does, and `declaredAs` the innermost block the
Repository holds for it, so what a module from elsewhere made is `declaredAs` the call. One block
may be deployed as many.

It is `provisionedFor` what it serves, and that one's owner is accountable for it (see *What a
resource is for*). One no State lists, such as a load balancer a Kubernetes manifest caused, says so
the same way. One `declaredAs` nothing is a gap in what the estate has read of the code, except
where its Component is a program or a templated chart, or its State has no Component, where it is
normal. One for nothing the estate can name is still held, and its cost is reported as unattributed,
never guessed.

Not a confirmation that the thing is running now, which is a query to the provider. Not an entry of
a State that has no provider id, such as a generated password. Not a replica, pod, or task, a
Kubernetes namespace, or the workload object a Deployed Instance deploys. Not an Identity and not a
Cloud Account, even where a module creates one: those are keyed by their own classes.

*Aliases:* "cloud resource".

### State

The record an infrastructure tool keeps of what applying a Component for one target made: a
provisioning tool's state file, or a stack the provider holds. A later run for the same target
updates it, so a root applied once for dev and five times for prod has two States.

A State joins what is real to the code and the run that made it. It is `appliedFrom` the one
Component it was applied from, where one is known, which gives its Repository; it is `recordedIn`
what holds its record; the Deployed Resources it lists are `trackedBy` it; and a Pipeline `updates`
it. It is for nothing itself: each resource it lists says what it is for, and one State may list
resources for dev, for prod, and for the platform. It carries a `sourceKind`, the tool that keeps
the record: `terraform`, `cloudformation`, or `pulumi`. A `cdk` Component's State is
`cloudformation`, because that is what keeps it.

A chart, a directory of Kubernetes manifests, and what a deployment controller applies leave no
State. What they put in a cluster is a Deployed Instance, and no record of theirs lists what a
provider made because of them.

A State exists once the location of its record is known, before its contents are read: a state file
found with no code is one. Until they are, what it made is reported as not read, never as nothing.
Where no location is known for infrastructure code that leaves one, no State exists, and the
Component is reported as having no State found, never as not applied. Where its record is kept is
then a question to ask.

Not the code, which is a Component. Not a new record for every run. Not a Pipeline, which applies a
Component. Not a Deployed Instance, which is software deployed somewhere. Not Core Infrastructure,
which is what shared things are for.

### Identity

Something that acts: the role a deploy job assumes, the role a workload runs as, a service
principal, a managed identity, a permission set people assume, a Kubernetes user. A workload, a
pipeline, or a resource `runsAs` it; a practitioner operates what is in a Cloud Account through one
the account is `accessedAs`. Not a Declared or Deployed Resource: many identities are provisioned
for nothing in the estate and have no declaration, such as a permission set created in a console,
and that is normal rather than a gap; and some live in no cloud account, such as an identity
provider's group or the OIDC subject a role trusts. The role or service account a repository's files
declare is a Declared Resource, and the Identity is `declaredAs` it. Not a Workstation Identity, the
credential one workstation holds for it. Never a human principal: a user account named after a
person stays out.

### Workstation Identity

A credential held on one workstation that a local process uses to act in the estate: a named
profile, a cluster context, a cached sign-in. It `actsOn` the Cloud Account or cluster its
configuration points it at, and it `assumes` the Identity its configuration names or hands
authentication off to, where it has one. Its key is whatever lets its implementation activate it
again. It is local to the workstation: no source the estate shares establishes one, and it is in no
graph that leaves the workstation. Not the principal it leads to, which is an Identity. Not a
person, though it may hold what identifies the practitioner at its workstation, such as a store path
under their home directory, because it never leaves that workstation; a sign-in as the
practitioner's own user account assumes nothing, because no Identity is a person, while one that
names a permission set or role assumes that. Not the credential name a repository's scripts pass,
which is a value on an Access. Never a secret value.

*Aliases:* "profile", "local credential".

### Cloud Account

An AWS account, a GCP project, an Azure subscription: the provider-defined unit that Deployed
Resources and Identities sit `within`, that people reach through the Identities it is `accessedAs`,
and that charges belonging to no resource land on. A place things live, not a thing that runs, so it
is not a Declared or Deployed Resource, and not in Scope, which holds the units a practitioner
defines. Member accounts are `within` the payer or organization they bill to.

*Aliases:* "account", "project", "subscription".

### Repository

A version-controlled store of files. Where things are declared; neither software nor runtime.

Its Components and its Pipelines say what it holds. That it was read and holds none is recorded as
looked and not found (section 8), which is told apart from a Repository nobody has read.

A Repository that is renamed or transferred to another owner is the same Repository (see *Identity
and keys*).

*Aliases:* "repo".

### Pipeline

A CI/CD definition file, such as a GitHub Actions workflow or a `.gitlab-ci.yml`, contained by its
Repository. Every definition file is a Pipeline, whether or not any
of its jobs relates it to anything else. A job is never an entity: it is a discriminator on the
relations out of a Pipeline.

### External System

Something the estate references and nothing in it provisions: a tool a thing is observed by, such as
Datadog or PagerDuty; a hosted destination a Pipeline delivers to, such as npmjs.org or Docker Hub;
or something a runtime thing reaches beyond the estate, such as a hosted API a workload calls or the
interconnection fabric a dedicated link lands on. Anything with a class of its own is not an
External System: a role is an Identity; a cluster, registry repository, or bucket is a Deployed
Resource; an account is a Cloud Account; a connection to a fabric the estate holds is a Deployed
Resource; an API another Application in the estate serves is that Deployed Instance.

A system the organization runs outside every Cloud Account, such as a database in its own data
center or the router a tunnel ends at, has the provider `on-premises`. Its kind says what it is,
as for any External System, so an on-premises database is keyed `on-premises`, `database`, and its
name. `on-premises` covers whatever the organization runs outside every Cloud Account, in its own
building or in a colocation facility: the provider names who runs a system, never the facility it
sits in. A system in a cloud no source the estate reads reports is not `on-premises`: it is an
External System whose provider is that cloud's.

An External System reached at an address, such as the host a Pipeline publishes to or the host a
workload calls, is keyed by its kind and that address, and its provider is a value on it: the
address is what every reference to the system reduces to, whoever reads it. A system with no
address of its own, such as a database known by its name, is keyed by its provider, kind, and name.

What is first referenced as an External System may later be reported as a Deployed Resource, once
a source the estate reads covers its provider. The External System is then invalidated with
`prov:invalidatedAtTime`, never rewritten, and the references to it are read again against the
Deployed Resource.

### Team

A group that owns things and is accountable for them, named as its sources name it. It contains no
one: who is on it is outside the estate.

Two handles, such as `@acme/platform` in a code owners file and `group:platform` in a catalog, are
aliases of one Team only where a source or a practitioner says so, never because the names are
alike. When two Teams are confirmed to be one, the one whose name the source or practitioner gives
as the Team's stays and gains the other's names as aliases; the other is invalidated, never
rewritten, and what it owned is read again against the one that stays.

*Aliases:* "owner".

## 5. Relations

Every relation joins two entities and declares its inverse. Provenance relations read from subject
to context (`implementedIn`, `configuredIn`, `provisionedFor`, `declaredFor`); causal relations read
from cause to effect (`triggers`, `deploys`, `updates`, `deliversTo`).

A relation that carries data of its own, a deployment's job and variables, is stated as the
relation, and the data is put on a **detail**: an RDF 1.2 reifier of that relation's triple. The
relation is the fact: `pipeline deploys instance`. A detail is optional, and one relation may have
several, told apart by their key (section 6). The detail's class names the relation it describes
(`Deployment` for `deploys`); it is how the vocabulary stores a relation's data, and it is not an
entity. In Turtle the annotation syntax states both at once:

```turtle
:deploy-yml estate:deploys :user-svc-prod
    ~ :deploy-yml.deploys.user-svc-prod.deploy-prod
    {| estate:job "deploy-prod" |} .
:user-svc-prod estate:configuredIn :shop-deploy
    ~ :user-svc-prod.configuredIn.shop-deploy.values-prod
    {| estate:writesPath "values-prod.yaml" ; estate:writesField "image.tag" ;
       estate:atCommit "abc123" ; estate:declaredValue "main-851dfd9c" |} .
```

A reifier describes a triple without asserting it, so the relation a detail reifies must be
asserted too; the annotation syntax does this, and section 7 requires it of every estate graph.

| Relation | From | To | Carries |
|---|---|---|---|
| `declaredIn` | Pipeline, Core Infrastructure | Repository | |
| `partOf` | Declared Resource | Component | |
| `requires` | Component | Component | |
| `appliedFrom` | State | Component | |
| `recordedIn` | State | Deployed Resource, External System | |
| `trackedBy` | Deployed Resource | State | |
| `declaredAs` | Deployed Resource, Identity | Declared Resource | |
| `deployedInto` | Deployed Instance | Scope | |
| `implementedIn` | Component | Repository | |
| `placedUnder` | Environment | Application | |
| `instantiatedFrom` | Deployed Instance | Component | |
| `configuredIn` | Deployed Instance | Repository | path, field, commit, declared value |
| `triggers` | Pipeline | Pipeline | job, variables sent |
| `deploys` | Pipeline, Deployed Instance | Deployed Instance | job, variables set |
| `updates` | Pipeline | State | job, variables set |
| `builds` | Pipeline | Component | job, tag scheme |
| `deliversTo` | Pipeline | Deployed Instance, Deployed Resource, External System | job |
| `pullsFrom` | Deployed Instance | Deployed Instance, Deployed Resource, External System | image reference, pull secret name |
| `provisionedFor` | Deployed Resource | Environment, Core Infrastructure, Application, Deployed Instance | |
| `declaredFor` | Declared Resource | Environment, Core Infrastructure, Application | |
| `runsOn` | Deployed Instance | Deployed Resource, External System | |
| `within` | Deployed Resource, Identity, Cloud Account | Cloud Account, Deployed Resource | |
| `connectsTo` | Deployed Instance | Deployed Instance, Deployed Resource, External System | |
| `attachedTo` | Deployed Resource | Deployed Resource, External System | |
| `readsSecretsFrom` | Deployed Instance, Pipeline | Deployed Instance, Deployed Resource, External System | path or name |
| `observedBy` | Deployed Instance, Environment, Deployed Resource | Deployed Instance, Deployed Resource, External System | the tool's identifiers |
| `runsIn` | Pipeline | Deployed Instance, Deployed Resource, External System | the CI system's identifiers |
| `copiedTo` | Runtime | Runtime, External System | copy kind, configuring resource or job |
| `restoresFrom` | Pipeline, Runtime | Runtime, External System | job, sources restored |
| `accessedAs` | Cloud Account | Identity | declared credential name |
| `runsAs` | Deployed Instance, Deployed Resource, Pipeline | Identity | job |
| `assumes` | Workstation Identity | Identity | |
| `actsOn` | Workstation Identity | Cloud Account, Deployed Resource | |
| `trusts` | Identity | Repository, Identity, Deployed Resource | |
| `ownedBy` | Application, Component, Repository, Core Infrastructure, Cloud Account | Team | |

### Containment

`declaredIn` and `deployedInto` are containment: the parent is part of the child's key, so each has
exactly one. `declaredIn` is the Repository whose files declare a Pipeline or a Core Infrastructure.
A Declared Resource has none: it is `partOf` a Component, and its Repository is the one that
Component is `implementedIn`. `deployedInto` is the one Scope a Deployed Instance is deployed into:
an Environment, or the Core Infrastructure that installs it.

`implementedIn` is the Repository that holds a Component's code. A Component has exactly one, which
is part of its key. `partOf` runs from a Declared Resource to the one Component whose path holds its
block, the one with the nearest path where one Component's path is inside another's; its inverse is
`hasPart`.

### What a Component uses

`requires` runs from a Component to a Component it uses directly; its inverse is `requiredBy`. A
library or a deployable requires the libraries its manifest names, a root the modules it calls, a
directory of manifests the shared directory it builds on, and a chart the charts it depends on. Both
ends are in the estate: a public package is never a Component and draws no relation. A use in
another Repository is matched by the `packageName` the used Component's manifest declares, or, for a
module or a chart, by the Repository and path its source names. The relation carries no version.
What a Component uses indirectly is found by following the chain.

### Identity declarations

An Identity is `declaredAs` the Declared Resource whose declaration creates it, where the estate has
read one. It has at most one at a time, and many have none, which is normal and not a gap. The join
is by the provider's identifier: a declaration is an Identity's when the identifier it gives, read
with every file it is computed from cited, is the Identity's key. A declaration whose identifier
still names a variable no cited file sets draws no `declaredAs` until the value is read, and its
Declared Resource is in the graph meanwhile. A declaration alone establishes no Identity: what
establishes one is a workload, a pipeline, or a resource that acts as it, a Cloud Account operated
through it, a trust policy that names it by its provider identifier, as a role's policy names an
identity provider's group or an OIDC subject, or a report of it, such as a provisioning tool's
record, which gives the identifier and the declaration together. It is not `declaredIn`: an Identity
is keyed by its provider's identifier, so no Repository is part of its key, and an Identity that
comes to be declared in another Repository is the same Identity, its earlier `declaredAs`
invalidated and never rewritten, `declaredAs` another Declared Resource. The Repository that
declares it and what it is for are the Declared Resource's: its Component's Repository, and its
`declaredFor`.

### Declaration and deployment

`declaredAs` runs from a real thing, a Deployed Resource or an Identity, to the Declared Resource
whose declaration produced it: this is the code that made it. For a Deployed Resource it is as
whatever reported the resource says; for an Identity, by its provider's identifier (see *Identity
declarations*). Each has at most one current `declaredAs`.

**What is real is never joined to a block of code, except to the block it was made from.** An
Instance connects to a database, not to the code that declares one, and a Pipeline pushes to a
registry, not to a block. So the only relation that joins the two is `declaredAs`, which says which
code made a thing. Where the real thing is not known yet, the relation is not recorded, and it is
recorded once a State or the provider reports the thing or a practitioner confirms it. The estate
states what is known to be so, and never holds a relation only because something must be there. Nor
is one block joined to another: where a block refers to another, that is in the file, and the
connection, the attachment, the copy, or the trust is between what the two made, with the block's
lines as its evidence. A block says where a thing came from, and never acts.

**A walk crosses `declaredAs` in one direction, up or down, and never both.** One block is applied
for many targets, so the Deployed Resources `declaredAs` it are dev's and prod's alike, and the
elements of a repeated block or a module call are several within one target. A walk that went up to
the block and down again would give one the facts of another.

- **From a Deployed Resource, go up and stop.** Its own facts come first. Where it has no value such
  as a `region`, the block's stands in. It is reported as read from the code, which may not hold for
  this one. The walk ends there and never comes down to what else the block made.
- **From a Declared Resource, go down.** A question about the code, such as what a change to it
  affects, is about everything made from it, for every target.

### States and their records

`appliedFrom` runs from a State to the one Component it was applied from; its inverse is
`appliedAs`. It is absent where the code is not known, or where no Repository in the estate holds
it.

`trackedBy` runs from a Deployed Resource to the State that lists it, so it holds whether or not the
code that declares the resource has been read. When a State stops listing a resource, its
`trackedBy` is invalidated, never deleted, so which State it was in stays known. It says which State
tracks the resource now and not what first created it: a resource created by hand and imported is
tracked the same way. A Deployed Resource reported only by the provider, such as a line in a billing
export, has none.

`recordedIn` runs from a State to what holds its record now: the bucket or other resource a state
file is kept in, or an External System, for a hosted service that keeps it. A stack the provider
holds has none: its `recordAddress` names the account and region it is in, and an answer says the
provider keeps it. It is how the States kept in a resource are found. It carries nothing: where in
the holder the record is, such as a state file's path in its bucket, is in the State's
`recordAddress`, exactly as the tool writes it and never normalized. An address assembled from
several files cites each. A part no cited file sets is not filled in: the State waits, as any value
computed from unread variables does, until it is read or confirmed. Where the holder is not in the
estate, or is known only from its declaration, the State has no `recordedIn`, still has its
`recordAddress`, and the holder is reported as not read.

A record kept only on whatever machine applies a Component is not a State, and is in no estate
graph: no other reader can read it, and two machines applying the Component keep two records that
disagree. Nothing about it is recorded, and the Component is one with no State found. What applying
it made is in the estate only where the provider reports it or a practitioner confirms it, with no
`trackedBy`. Once the record is kept in a shared place, the State exists.

The settings a State was applied with are read from the job that `updates` it, which names the files
and stores it takes them from. The settings of a Deployed Instance are read from the files it is
`configuredIn`, and from the job that `deploys` it.

A record's holder is in the estate as any resource is. A record often holds secret values, so
whatever can read its holder can read every State `recordedIn` it.

### What a resource is for

Two relations say what a thing is for. `provisionedFor` runs from a Deployed Resource, which is
real, and `declaredFor` from a Declared Resource, which is code: nothing is provisioned by being
written. Neither says where the code is, which its `partOf` does. Each ends at the first of these
that fits, so that two readers with the same evidence name the same one:

1. A **Core Infrastructure**, where the code it comes from is shared infrastructure code, kept for
   no single Application, however few Instances or Environments use what it makes (see *Core
   Infrastructure*).
2. A **Deployed Instance**, for `provisionedFor` only, where it is applied as part of deploying that
   Instance alone, or serves that Instance alone, such as its queue or its load balancer.
3. An **Environment**, where it is applied for one Environment of one Application, or serves several
   of its Instances.
4. An **Application**, where it is applied once for the whole Application, such as its DNS zone.

A State is for nothing: it is a record, and one may list resources for several things. Evidence
about a whole State, such as a practitioner's confirmation that all it lists is for one Environment,
is asserted on each resource it lists, citing the same evidence. A Declared Resource may be
`declaredFor` several Environments, because one block may be applied for each, and never for a
Deployed Instance, because each place the block is applied has an Instance of its own. A Deployed
Resource is `provisionedFor` at most one thing. A queue one Instance uses is for that Instance, and
once a second Instance of the Environment uses it, it is for the Environment. A resource that an
Instance of another Application uses is still for its own: that Instance `connectsTo` it. A block of
shared code may be `declaredFor` several Core Infrastructures, one for each target.

What a Deployed Resource is for is its own `provisionedFor`, and where it has none, what its
declaration is `declaredFor`, where that is one thing. A declaration for dev and prod does not say
which of the two one load balancer is in, so the load balancer says it itself, from what the
provider reports of it, such as the cluster and namespace its controller tagged it with.

Where neither is known, what the thing is for is reported as not known until a practitioner
confirms it, never guessed from a name, an account, or which workloads use it. Cost and ownership
stop there. Nothing is provisioned for a Component.

### Placement

`placedUnder` and `instantiatedFrom` attach a parent the practitioner's picture has but the evidence
that produced the entity did not assert. Each is resolved by name when either side arrives, or
chosen where names do not settle it. How it was resolved is provenance, as for any fact (section 8):
a match is generated by the activity that made it, and a choice is attributed to the agent that
confirmed it.

### Delivery

`deploys` runs from what rolls software out to the Deployed Instance it rolls out: a Pipeline, or a
deployment controller, which is itself a Deployed Instance that picks up what a Repository declares
and rolls it out. `updates` runs from a Pipeline to each State one of its jobs updates, so where one
root is applied for dev and for prod it says which job is prod's. The code is what that State is
`appliedFrom`. A chart or a directory of manifests leaves no State: a Pipeline or a deployment
controller `deploys` the Instances it holds, and each is `instantiatedFrom` it. One job may do both,
as one that applies a root which rolls out a function `updates` the State and `deploys` the
function.

So what changes a Deployed Resource is reached through the State it is `trackedBy` or the Instance
it is for, and two Pipelines that apply two roots for one Core Infrastructure are told apart. What
deploys an Environment is what `deploys` the Instances `deployedInto` it and what `updates` the
States that list the resources `provisionedFor` it.

A job that applies infrastructure code whose State is not known has no `updates` for it, and where
that State is kept is a question to ask. `updates`, and `deploys` from a Pipeline, carry the job and
the variables the job sets, such as one that selects what it deploys.

What only reacts to something already applied in a cluster does not deploy it. A controller that
makes a load balancer a manifest asks for is not what deploys it, and an operator that starts a
database a chart asks for does not deploy it: whatever applied the chart does. What is applied with
no software in it, such as manifests that ask only for a load balancer, is joined to neither the
Pipeline nor the controller that applies it, and what applied it is reported as not known.

`configuredIn` runs from a Deployed Instance to each Repository its settings are written in, such as
the values file a chart is deployed with or the manifest a deployment controller picks up. It is not
what deployed the Instance, which `deploys` says, nor where its code is, which is the Repository of
the Component it is `instantiatedFrom`: the settings are often in a third place. An Environment has
none: the Repositories behind it are those of its Instances and of the code for what is
`provisionedFor` or `declaredFor` it. The relation carries the declared version. Where a file in the
Repository states which version to deploy, its Declared Version holds the path, the field, the
commit it was read at, and the value there, one for each file that states one. The Repository is the
relation's target. The declared value is the one fact on a relation that changes with every deploy,
so an implementation may hold it as data refreshed at each reading of the pinned location rather
than as part of the fact it asks a person to review, provided it is the value at the commit the
location was read at.

`runsIn` runs from a Pipeline to the CI system that runs it, with the identifiers that system knows
it by, so its runs are looked up there. Runs and their results are the CI system's and are not in
the estate. The CI system is a Deployed Instance where the organization runs it, a Deployed Resource
where a cloud provider supplies it, and an External System where somebody else hosts it. A Pipeline
has the relation only where its CI system knows it by something other than its key: a pipeline in
GitHub Actions or GitLab is known by its repository and path, which its key holds, while a Jenkins
job, a CircleCI project, or a Buildkite pipeline has a name of its own. It is not `declaredIn`,
which is the Repository that holds the definition file, and is where the Pipeline is changed.

`builds` carries the job and the tag scheme, `$CI_COMMIT_SHA` or a version scheme, which links what
is declared in an Environment to the commit it came from; the artifact itself is not modeled.
`triggers` carries the variables one Pipeline sends another. None of `triggers`, `deploys`, and
`updates` says whether it runs automatically or on which branch: that is the job's rule, read in the
cited file.

A registry is where build meets runtime. A Pipeline `deliversTo` the image repository it pushes to,
and a Deployed Instance `pullsFrom` the one its manifest's image reference names, with that
reference and the name of any pull secret on the relation. Push and pull meet at the image
repository, a Deployed Resource `within` its registry, or at the Deployed Instance that serves a
self-hosted registry. As with secret stores, a registry is a role: the registries in an estate are
the targets of these two relations. Tags, digests, and what was pushed or pulled when are live and
the registry's.

### Where a Deployed Instance runs

`runsOn` is what an Instance runs on: a cluster, a virtual machine, a function runtime, or a machine
the organization runs outside every Cloud Account, an External System whose provider is
`on-premises`. The deployment names it, as the kube context, cluster, or service it targets, and the
Instance carries it as a `deployTarget`, exactly as written and cited, one for each way its sources
write it. A `deployTarget` is evidence for what the Instance runs on and never what tells two
Instances apart: a job may write a context name where a controller's manifest writes an address, and
two controllers may each write the same address for the cluster they are on. An address that means
the cluster a controller is on names what that controller `runsOn`. A target no cited file sets,
such as a variable the CI system holds, is asked.

It ends at the Deployed Resource a State or the provider has reported or a practitioner has
confirmed. Until one is known, the Instance has no `runsOn`, and the answer is its `deployTarget`
and that what it names is not known yet, never that it runs on nothing. That is a question a
practitioner can answer: the provider's full name for the target is enough to hold it as a Deployed
Resource. A question that starts at a resource names the Instances whose target is not known yet,
because any of them may run on it.

An Instance runs in one place. Software deployed to two clusters in one Environment is two
Instances, each with its own `runsOn`, Declared Version, and what `deploys` it, so
two clusters on different versions are two Instances that say so.

Where a deployment names several resources one inside another, `runsOn` ends at the most specific
among them. A Kubernetes workload `runsOn` its cluster, never its namespace, because neither the
workload nor the namespace is a Deployed Resource; a serverless deployment `runsOn` its function;
and a deployment to a container service the provider gives an id of its own `runsOn` that service,
which is `within` its cluster. So what runs on a cluster is every Instance that `runsOn` it or a
resource `within` it. Whether a resource hosts one Instance or many is read from its type. An
Instance's Cloud Account is derived through `runsOn`, never stored beside it.

A Compose file is evidence for Deployed Instances, as a chart is. Each service it starts is a
Deployed Instance, a database from a public image among them, that `runsOn` the host the file is
started on; what one reaches is a `connectsTo`, read from its configuration. Its networks and
volumes are the host's own and are not in the estate.

### Ownership

An owner is a Team. `ownedBy` holds only a stated owner: one a practitioner confirms or a source
that names a Team as the owner states, such as a catalog. Its domain is what a Team can be stated to
own: an Application, a Component, a Repository, a Core Infrastructure, or a Cloud Account.

**What a code owners file says is read, not stored.** The file is in a known place in its
Repository, so the rule matching a Component's path is read when the question is asked, and the
answer is never stale.

**The team that owns a Component** has one answer, found in this order:

1. The Team named by the code owners rule that matches the Component's path and does not match every
   path.
2. The owner stated on the Component.
3. The Team named by a code owners rule that matches every path.
4. The owner stated on its Repository.
5. Otherwise no owner is recorded, and the answer says so. It is never filled from commit history or
   a name.

A rule that names only individuals gives no owner. The answer always says where the owner came from:
a rule for that Component's path, a default, or a practitioner's confirmation. A default is the
Repository's owner, or a rule that matches every path, and is reported as a default worth
confirming, never as an owner stated for that Component.

**The Team accountable for what runs** is a separate answer: the owner of the Application a Deployed
Instance runs in. A Deployed Resource has no owner of its own: the Team accountable for it is the
owner of what it is for (see *What a resource is for*), and what is for one Deployed Instance has
the same owner as that Instance. A Declared Resource has none either: the Team that maintains it is
the owner of its Component, which may differ from the Team accountable for what it made. An
Environment's owner and a Pipeline's are derived from their Application and Repository.

### Access

`accessedAs` runs from a Cloud Account to an Identity people use to operate what is in it, such as a
role they assume, read from a repository that names it for that account. A resource leads to its
account, and the account to its Identities, so an Environment that spans accounts is reached through
each. It is not the Identity a pipeline acts as: a role only a pipeline can assume, or a profile a
job writes for itself, is no credential a workstation holds, and it is a `runsAs`. It is not the
account the Identity is `within`, which the Identity states itself: an Identity `within` a central
account `identity-host`, assumed to operate `shop-prod` and `shop-data`, is what both are accessed
as, and stays `within` `identity-host`. What it may do in the account is a read of the provider.

Its Access carries the `credentialName` a repository's scripts pass, where one does: the team's
agreed name for the credential, so that a Workstation Identity held under that name is a candidate
for the Identity. A name or an account a repository states with no Identity it maps to, or an
Identity whose account is not known, is not in the graph: as with an identifier that still names a
variable, the fact waits until it is read or confirmed.

`runsAs` is the Identity a workload, a pipeline, or a resource acts as. A Deployed Resource has one
where the provider gives it a role of its own, such as the role a cluster's machines pull images
with or the role a managed data transfer reads a database as. It is not a role that `trusts` the
resource: a cluster hands that one out to what runs on it and does not act as it. A Pipeline's
carries the job that acts as it, one detail per job, because the jobs of one definition file
commonly assume different roles, such as one per Environment, and a question about what a deploy
reaches has to follow the job that deploys.

`trusts` runs from a principal to what its trust policy allows to assume it: a Repository, whose
pipelines may, another Identity, or a federation provider, such as a cluster's OIDC provider that
workloads assume roles through. A policy that names one definition file in a Repository also ends at
the Repository, because whoever controls the Repository controls the file; that limit is a read of
the cited policy. It is not where the principal is declared, which is its `declaredAs`: most roles
trust no Repository.

It starts at an Identity, never at the block that declares one, so a dev role and a prod role one
block declares are told apart. A role or service account that is declared and that no Identity is
`declaredAs` states no trust. An answer about what a repository can reach lists each of those
apart, with its cited policy, so that a role known only from code is never passed over.

The policy is cited wherever it is written: one declared apart from its principal, as a separate
binding, is the evidence and not where the relation starts. A question that starts from a role needs
no relation, because the policy is in the file the declaration cites; a question that starts from a
repository, what it can reach if compromised, would otherwise be a search across every repository
that declares roles. Chained assumption is a multi-hop walk from principal to principal. The walk
ends at roles and the accounts they are within: what a role permits is a read of its cited policy,
never an effective permission.

`assumes` runs from a Workstation Identity to the Identity it lets a local process act as. It is
established where the credential's own configuration gives that Identity's provider identifier, such
as the role a profile names, or where the configuration hands authentication to a command that gives
it, or to another Workstation Identity on the same workstation, such as a cluster context whose
sign-in command names a profile. A principal the command gives itself, such as a role it is told to
assume, is the one the credential acts as. Otherwise the credential `assumes` what the one it names
assumes, and where that one signs in through another in turn, the Identity at the end of the chain:
each link is read from a configuration on the workstation, and the tool makes the hand-offs when the
credential is activated. A command that gives no principal and names no credential the workstation
holds establishes nothing. A name that matches an Access's credential name is a candidate and never
the relation, because one name may lead to different principals on different workstations. It is not
`runsAs`, whose subject is a workload, a pipeline, or a resource, and not `accessedAs`, which is
read from a repository and says which Identity a Cloud Account is operated through. Only a source
the estate shares establishes an Identity, so a Workstation Identity whose configuration neither
names a principal nor hands authentication off to a credential that does, such as a sign-in as the
practitioner's own user account, or whose Identity is not in the estate, assumes nothing, and is
reached by what it `actsOn`.

`actsOn` runs from a Workstation Identity to what its configuration points it at: the Cloud Account
a profile signs in to, the project a configuration sets, each subscription a sign-in lists, or the
cluster a context names. A context's namespace is not what it acts on: it is a default any command
can override, and the context reaches every namespace in the cluster its principal is allowed into.
It is read from the credential's own configuration and held only on that workstation, as `assumes`
is. A credential reaches what it acts on and everything `within` that, so a walk from the thing to
be operated, a Deployed Resource or what a Deployed Instance `runsOn`, up its `within`
chain meets every credential that can be pointed at it, nearest first: a context that acts on a
cluster comes before a profile that acts on the account the cluster is within, because a workload in
the cluster is operated through the cluster's own interface. A credential that acts on several, as a
sign-in that lists several subscriptions does, is activated pointed at the one the walk matched,
never at the default its configuration selects, which may be another. One Environment spans
accounts, clouds, and tools, so the walk starts from the thing, not the Environment. It is not
`accessedAs`, which is read from a repository and says which Identity people use in an account, and
not `assumes`: a credential that acts on an account says where it points, not that what it acts as
holds any right there, which the provider answers when the credential is used.

The two chain. From a Cloud Account, `accessedAs` leads to the Identity people operate it through,
and `assumedBy`, the inverse of `assumes`, leads from that Identity to the credential this
workstation holds for it; `declaredAs` leads from the same Identity to the declaration that
creates it. Here the `platform` repository declares the role `shop-prod-admin`, `shop`'s scripts
pass the profile name `prod-admin` to operate prod, and one workstation holds a profile for the
role:

```turtle
:shop-prod-account estate:accessedAs :role-shop-prod-admin
    ~ :shop-prod-account.accessedAs.role-shop-prod-admin
    {| estate:credentialName "prod-admin" |} .
:role-shop-prod-admin estate:within :identity-host ;
    estate:declaredAs :platform.role.shop_prod_admin .
:platform.role.shop_prod_admin estate:partOf :platform.identity .
:platform.identity estate:implementedIn :platform .
:workstation.prod-admin estate:assumes :role-shop-prod-admin ;
    estate:actsOn :shop-prod-account .
```

Every statement but the last is read from a repository and is the same for every reader. The last is
held only on the workstation that holds the credential, so "which of my credentials reaches prod" is
answered there and nowhere else, and "where is that role declared, and who owns it" is answered the
same for everyone.

### Reach

`connectsTo` is what an Instance reaches, read from the connection strings, hostnames, environment
variables, and service references in its configuration: a Deployed Resource such as a Redis cluster,
or another Instance whose endpoint it calls. It always starts at a Deployed Instance, the code in a
function as much as a server. A resource the provider runs that is set to read another, such as a
managed data transfer, is `attachedTo` it. It ends at whatever the address can reach: an address
that resolves only inside a cluster, at the Instance on the same cluster, and one that several
Instances serve, at each of them. Where what the configuration names is not known yet, there is no
`connectsTo` until it is. Connecting is not membership: what an Instance reaches does not serve its
Environment for that. It is cited, never inferred from a name. What a connection means at runtime,
sessions, retries, leader election, is a reading of the manifest the relation cites.

`attachedTo` is how resources are wired together: it runs from a Deployed Resource to another that
its source reports it refers to, a cluster to its subnets and security groups, a load balancer to
its subnets and target group, a NAT gateway to the subnet it was deployed into, a peering to each
network it joins, a managed data transfer to the database it reads. Nothing calls anything for that.
It is what deleting a shared resource breaks, and a walk follows it in either direction. It is not
`within`, which holds for a resource that cannot exist outside another.

What an Instance calls beyond the estate, such as a hosted API, and what a resource is attached to
beyond it, such as the interconnection fabric reported as a dedicated link's far side, is an
External System. Resources in different networks attached to the same External System meet there,
which is one way networks in different clouds are joined; the other is one network's resources
referencing the other's directly, such as a tunnel naming its peer. An External System's own
connections are not the estate's to describe, so neither relation runs from one.

*Aliases:* "depends on", for `connectsTo`.

`readsSecretsFrom` carries the path or name read, never the value. It ends at the secret where that
is a Deployed Resource of its own, and otherwise at the store, with the path on the relation. What a
self-hosted store's outage reaches is a walk back along these relations.

### Copies and restores

`copiedTo` runs from a runtime thing to what holds a copy of its data, as a declaration names it:
the bucket a database is exported to, the vault or backup plan that holds a volume's or a cluster's
backups, a replica in another region, a self-hosted backup store, which is the Deployed Instance
that serves it, or a hosted backup service, an External System. A database deployed from a chart
is a Deployed Instance and is `copiedTo` like any other source. Every `copiedTo` has a Copy whose
`copyKind` says what the copy keeps:

- `backup`: point-in-time copies, which a later change to the source's data, a deletion or a
  corruption, does not reach. Whether they outlive the deletion of the source itself, as copies a
  provider keeps for a resource may not, is a read of the declaration that configures them.
- `replica`: a continuous copy that follows the source's changes. Most replicas receive the
  source's deletions too; whether one is configured not to is a read of its declaration, so a
  replica is never counted as surviving a bad delete without that read.

The kind is read from the declaration that makes the copy, and one relation and one walk serve both,
because the question "where else does this data exist" needs both and the question "what survives a
bad delete" needs them told apart. A Copy also carries `configuredBy`, what configures it where that
is neither end: the Deployed Resource that is a backup plan apart from the vault it writes to, or a
transfer job between two buckets, the Deployed Instance of a scheduled backup workload, or the
Pipeline whose scheduled job makes the copy, such as a nightly export, with the job on the Copy,
which a Copy carries exactly when a Pipeline configures it. A schedule, a retention, a lag, and
whether a replication is synchronous are reads of the cited declaration.

**A resource is never `copiedTo` itself.** Backups a provider keeps for a resource, such as a
managed database's automated backups or a disk's snapshot schedule, are a setting of that resource,
and the resource carries it as `managedBackup`: `true` where its declaration or the provider says
the provider keeps backups of it, `false` where one says it keeps none, and absent where neither
says. A declaration that sets nothing about backups says neither, even where the provider keeps them
by default, and the provider's report settles it. Absent means not known, never none. A block whose
setting is computed from a parameter carries no value, and each Deployed Resource `declaredAs` it
carries its own. Where the two disagree, the Deployed Resource's is what the provider keeps. The
value is cited and has an as-of, and an answer gives both. How long the backups are kept, where, and
whether they outlive the deletion of the resource are not recorded: each is a read of the
declaration or the provider. They are never counted as held outside the account the resource is
`within`. A backup that names a holder, such as a backup service's vault, is a `copiedTo` that
holder, whether or not the resource also carries `managedBackup`. A copy within one resource that
its declaration places in several regions is not a `copiedTo` either: it is that resource's several
`region` values.

**A missing copy is "not recorded" or "looked and not found", never assumed.** A scan records what
it read (section 8). A copy may be configured outside the source's own declaration, by a backup plan
or a transfer job in another repository, so "looked and not found" holds only for the repositories
read: a resource whose cited declaration was read, with no `copiedTo` from it, keeps no copy that
any repository the estate read declares, and one whose declaration was not read has no copy
recorded. Where a file the scan read configures a copy whose source or holder is not known yet, the
scan's record says so, and the copy is reported as not known yet, never as none. An answer about
copies says which, and names the repositories it read.

`restoresFrom` runs from what restores data to the holder it restores from: a Pipeline's restore
job, with the job on the relation, or a scheduled job that is a Deployed Resource or deployed as a
Deployed Instance. It is how the restore tests and the recovery path of a copy are found: one job is
commonly both, and which it is reads from the file. `restoresFrom` ends at the holder, because the
holder is what the job reads. A job that restores from the backups a provider keeps for a resource
`restoresFrom` that resource, which has no other holder. The Restore carries `restoresCopyOf` for
each source whose copy the job's definition says it restores. That tells sources apart where the
holder keeps copies of several, such as one bucket holding several databases' exports, and keeps the
restore known where the copy at the holder is not recorded. Without it, the job is a candidate
restore for every source the holder keeps a copy of, and an answer says so rather than crediting it
to all of them. The schedule, the scratch target restored into, and whether the last run passed are
not recorded: the schedule is in the cited file, and runs are the CI system's or the provider's,
queried by the pipeline and job. A restore someone ran by hand, or a drill run from a runbook
nothing declares, is not in the estate.

```turtle

:orders-db estate:copiedTo :orders-exports
    ~ :orders-db.copiedTo.orders-exports.backup
    {| estate:copyKind "backup" ; estate:configuredBy :orders-export-job |} .
:orders-db estate:copiedTo :orders-db-replica
    ~ :orders-db.copiedTo.orders-db-replica.replica
    {| estate:copyKind "replica" |} .
:restore-drill-yml estate:restoresFrom :orders-exports
    ~ :restore-drill-yml.restoresFrom.orders-exports.restore-orders
    {| estate:job "restore-orders" ; estate:restoresCopyOf :orders-db |} .
```

### Networks

A network is not a class. A Declared or Deployed Resource that plays a part in how networks are laid
out and joined carries a `networkRole`, one of:

- `network`: an isolated address space that other resources are placed in.
- `subnet`: an address range within one network, which workloads and network resources attach to.
- `connector`: what joins a network to another network or to something beyond the estate, such as a
  peering, a transit attachment and the hub it attaches to, a tunnel and the gateway at each end,
  or a dedicated link.
- `exit`: what traffic from inside a network reaches the internet through, such as an internet
  gateway or a NAT gateway.
- `entry`: what the internet reaches inside a network through, such as an internet-facing load
  balancer or a public address.

The role is read from the resource's declared or reported type, and for a load balancer from whether
its declaration makes it internet-facing, and is cited like any fact. Most resources have none: a
database, a cluster, a route table, a security group. A module call declared as several resources
with different roles carries none, and its Deployed Resources carry their own. The role says what
part a resource plays, never what it joins: which networks a connector joins is its `attachedTo`.

A resource that cannot exist outside one network is `within` it: a subnet, a route table, or a
security group in its network. What attaches to a subnet or a network, a cluster, a machine, a
function, a load balancer, or a connector, is `attachedTo` it, because an attachment can change
while the resource stays the same.

**Placement.** A Deployed Instance is placed in a network when the resource it `runsOn` is
`attachedTo` a subnet `within` that network, or `attachedTo` the network itself where a resource
attaches to a network as a whole. An Instance with no `runsOn` has no placement known yet. Where
that resource is attached to neither, the walk climbs `within` to the first resource that does, such
as from a container service to its cluster. Where a step is not known yet, so is the placement, and
the answer says at which step it stops: the resource attaches to no network, which is one read of
its cited declaration, or what it attaches to has not been read.

**Attachment and connection.** A connector, exit, or entry is attached to a network when either is
`attachedTo` the other or something `within` it. Connectors joined by `attachedTo` in either
direction, such as a transit attachment and its hub, form a chain. Two networks are connected when a
chain of connectors joins them without passing through a third network. A path through a third
network is a candidate, because whether that network passes traffic on is a reading of its routes. A
hub is not a role: it is a connector many networks are attached to, counted. A connector whose chain
ends at an External System whose provider is `on-premises` is a hybrid connector. Whether routes and
rules let traffic take a connection is effective reachability, which the estate does not hold: it is
a read of the cited routes and rules, or one query to the provider for routes it propagates.

**Region and zone.** `region` is a provider's region a resource is placed in. `zone` is the
provider's stable identifier for a zone a resource is placed in, the same in every account.
`accountZone` is a zone's name as it reads in the Cloud Account the resource is `within`, for a
provider that names zones differently in each account. Each is copied verbatim from whichever
source states it, a declaration, the provider's report, or its billing export read by provider id,
and any of them may be absent. Where a provider's zone names are the same in every account, the
name is the stable identifier and is recorded as `zone`. A resource carries one value for each
region or zone a source names, so a Declared Resource whose declaration places it in several
regions, such as a database or bucket configured for two, carries each, and each of its Deployed
Resources carries the ones it is reported in. A provider's group of locations, such as a
multi-region name, is not a region: it is not recorded as one and is not expanded into the regions
it covers, because which regions a group covers is the provider's to say.

Two resources **share a region** when they are `within` Cloud Accounts of the same `provider` and
their `region` values overlap, and a connection or a copy **crosses a region** when the values on
its two sides share none; regions are the provider's names, so resources of different providers
never share one, and where either side has no region, or its provider is not known, the comparison
has no answer, never "the same".  Two resources share a zone when, under the
same provider, their `zone` values overlap, or their `accountZone` values overlap and they are
`within` the same Cloud Account; any other comparison is one query per account for the stable
identifiers of its zone names. None of the three is part of a
key. The cloud a resource is in is the `provider` of the Cloud Account it is `within`, never a value
of its own.

### Observation

`observedBy` carries the tool's identifiers exactly as the tool spells them, `service` and `env` for
Datadog, `service.name` and `deployment.environment` for OpenTelemetry, never normalized: the reader
knows the tool and the values and writes the query. Identifiers are recorded where their evidence
is. Each Instance's relation carries what its own manifest declares, so an inconsistency across one
Environment's Instances is visible; an identifier declared once for a whole Environment, such as an
agent's environment tag, sits on the Environment's relation and is not copied onto its Instances. An
Instance a tool knows by an identifier no file declares is a gap.  A Deployed Resource has the
relation where a tool measures it, such as the traffic a network link or gateway carries, even when
the tool knows it by its provider id, because which tool measures it is not in its key; the
measurement is live and the tool's. A Declared Resource has none, because a tool measures what a
block made and never the block: identifiers a block states, such as in its tags, are on the relation
of each Deployed Resource `declaredAs` it, citing the block. Nor does one observe: a tool known only
from its declaration observes nothing yet, and the relation waits until a State or the provider
reports the tool. Until then what observes the thing is reported as not known.

## 6. Identity and keys

**A key is what independent readings agree on, and nothing another repository would have to say
first.** A parent is in a key when two readings of different repositories must agree on it to
produce the same entity; otherwise it is a relation. An Application and an Environment are never
keyed by where they run: prod is one Environment on however many clusters. A Deployed Instance is,
because the place is what tells two of them apart, and a State is keyed by the address of its
record.

| Class | Key |
|---|---|
| Application | its identifying name at key establishment |
| Environment | its asserted Application name and its identifying name at key establishment |
| Component | the Repository that holds it, its kind, and the path it is at |
| Deployed Instance | its Scope's established key, its deployed name at key establishment, and what it `runsOn` |
| Repository | its canonical remote |
| Pipeline | its Repository and its definition path |
| Core Infrastructure | its Repository and the name of its target, where it has one |
| State | its kind and the address of its record |
| Declared Resource | its Component's key and the declared address within that Component |
| Deployed Resource | its provider and the provider's full name for it |
| Identity | its provider and the provider's identifier for it |
| Workstation Identity | whatever lets its implementation activate the same credential again |
| Cloud Account | its provider and the provider's id |
| External System | its kind and its address, where it is reached at one; otherwise its provider, kind, and name |
| Team | its name |

**A Repository is the same Repository when it is renamed or transferred.** Its key is its canonical
remote. Where evidence says that one remote is now another, such as the git host's redirect or a
practitioner's confirmation, the Repository takes the new remote, the keys that hold it follow, and
every relation and confirmed fact is kept. Without that evidence, two remotes are two Repositories:
a matching name joins nothing.

**A Component is keyed by where it is.** Its key is its Repository, its kind, and the path it is at,
its `componentPath`, which every reader of the Repository sees alike, whenever they read it. Code
put in another folder is a new Component there, and its relations are read again. The Component at
the old path is invalidated when nothing is there, and is the same Component, with its relations
read again, when other code is. What runs is not keyed by the code, so a Deployed Instance stays the
same Instance and is `instantiatedFrom` the new Component. A fact a person confirmed of the old
path, such as an owner, is not carried to the new one: it is confirmed again.

**A State is keyed by the address of its record.** The address, its `recordAddress`, is one string,
written the way the tool that keeps the record identifies it: the location a root's backend names;
or the account, region, and stack name, for a stack the provider holds. No Component is in the key,
so it is the same whether or not the State's code is known. A State whose record is no longer at its
address is invalidated, and a record at another address is another State.

**A Deployed Instance is told apart by its Scope, its name, and what it runs on.** The same software
in the same Environment on the same cluster is one Instance, however many sources deploy or describe
it and whatever each calls the cluster, and on another cluster it is another Instance. Where what it
runs on is not known yet, an answer says so. How an implementation holds such an Instance until then
is its own, as long as two found to run on one thing become one, with the facts of both.

**A Declared Resource is keyed by its Component and its address within it.** The Component's key
holds the Repository, the source kind, and the path, so two roots in one Repository never share one.
A block in another Component is another Declared Resource. The source kind names the address
grammar: for `terraform`, the block's address in its root or module, never the file it is written
in; for `cloudformation`, a template and logical id; for `kubernetes`, the object's kind, namespace,
and name, with the file where one Component declares the same object in several. A Kubernetes
manifest is how controller-created resources are declared: a `Service` of type `LoadBalancer`
declares a load balancer, and a `PersistentVolumeClaim` a volume. Applying the block for another
target changes nothing in the key, because each result is a Deployed Resource of its own.

**A repeated declaration is one Declared Resource.** Where one block creates several resources, as
Terraform's `count` and `for_each` do, the block is the Declared Resource, keyed by the block's
address, such as `secret.workload` or `bucket.archive`. Each element it creates is a Deployed
Resource `declaredAs` it, reported with the instance address the provisioning tool records for it,
such as `secret.workload["checkout"]` or `bucket.archive[0]`. The same holds for a module call with
`count` or `for_each`: every resource inside every element is `declaredAs` the call. The estate does
not evaluate a block's keys or count: which elements applying it for a target creates is the
provisioning tool's to compute and to report. A block whose count is zero for every target is still
declared, and nothing is `declaredAs` it.

**A module call is a block, and so is each block inside a module.** Nothing in a module is
evaluated. A block inside a module the Repository holds is a Declared Resource of the module's
Component, and the call is one of the caller's. A Deployed Resource is `declaredAs` the innermost
block the Repository holds for it, so what a module from elsewhere made is `declaredAs` the call. A
change to a module reaches what `requires` it.

**Identity and Cloud Account are keyed by their provider identifier**, because it is fixed before
anything is applied: an account id is issued when the account exists, and a role ARN is derivable
from its account and name. A declaration is cited when one exists. A value that still names a
variable, a secret, or a command whose value no cited file sets is not an identifier: the fact waits
until the value is read or confirmed, and is not in the graph until then.

The identifier is the full one: unique across the provider, so that two readers key one thing the
same way. A short name that is unique only within an account, a tenant, or a cluster is not an
identifier by itself. It becomes one where cited evidence says which account, tenant, or cluster it
is in, and is then written in the provider's full form or, where the provider has none, with the
identifier of what it is unique within: a service account known only inside one cluster is the
cluster's full provider name, the namespace, and the account's name. Until then the fact waits like
any value not yet read. A display name or an account alias is never the identifier. A Cloud
Account's is the permanent id its provider gives it.

**Where a provider gives a principal more than one full identifier, an Identity is keyed by the one
the provider's access policies take when they are written.** Where they take more than one, it is
the one built from the principal's name and the account it is in. What a policy's syntax puts around
the identifier, such as a prefix for the principal's type, is not part of it, and an identifier the
provider substitutes when it stores the policy is not the key. A source that gives another form
establishes the Identity only once a source gives both, such as the provider's own answer to a
lookup of one by the other, cited with its as-of. Until then the fact waits.

**An External System with an address is keyed by its kind and that address.** The address is the
host, or the host and the part of the path that names the system itself, in the one form every
reference to it reduces to: lowercased, without the scheme, credentials, a default port, or the
part that names something within the system, such as an artifact, a tag, or an object. A name a
provider issues in a namespace it keeps unique across all of its customers, such as a storage
bucket's, is an address in this sense. Its provider, who runs it, is a value on the External
System, recorded where a source states it or an agent confirms it and absent otherwise, so two
readers that disagree about who runs a system, or where one does not know, still key it the same
way. An address that still names a variable, a secret, or a command whose value no cited file sets
is not an address: the reference waits until it is read. A system with no address, such as a
database or a tool known only by its name, is keyed by its provider, kind, and name, because there
the provider is what tells two of them apart.

**A Workstation Identity is keyed by what activates it.** Its key is whatever lets its
implementation activate the same credential again: stable while the credential's configuration is
unchanged, never changed by another credential added beside it, distinct for two credentials a tool
would activate differently, and never carrying a secret. It may hold what identifies the
practitioner at the workstation, such as a path under their home directory or the account a sign-in
is held under. A Workstation Identity is in no graph that leaves the workstation and is never merged
with one from another, so no two implementations need to agree on its key, and this specification
does not fix what it is made of. Typically it is the tool and the selection passed to it, such as a
profile or context name, with the store the tool is pointed at where the tool reads more than one.

**A Deployed Resource is keyed by its provider id**: the identifier the provider gives it that is
unique across the provider, in the one form the provider uses in its own references, so that two
readers key one thing the same way. A thing the provider replaces under a new id is a new Deployed
Resource. Its declaration is what lasts across replacements, so a Declared Resource is keyed by that
instead.

### Descriptive names and rename continuity

A descriptive rename preserves an entity's established key. Current `name` and `alternateName`
values may change without changing that key, keys that incorporate it, or relationships referencing
it. Importing an established entity preserves its identity rather than deriving a new key from its
current name. The name inputs in the table establish identity once; they are not instructions to
recompute it after every rename. The identifying inputs already captured in the established key
remain fixed even when current Environment `applicationName` or Deployed Instance `deployedName`
values change.

Application, Component, Environment, Deployed Instance, and Team carry `alternateName` values. A
Team is keyed by its name, and another name or handle a source or a practitioner says is its own is
an alternate name. A new name nothing joins to it is another Team. For the first four classes, a
descriptive rename retains the former name as an alternate name, including through import. Existing
provenance is preserved; retaining a former name does not invent a past asserting agent or
timestamp. Core Infrastructure and Repository use `name` without adding alternate-name support in
this amendment.

An Identity's or Cloud Account's name is descriptive and may be unknown. Its key holds the
provider's identifier, so naming it, changing its display name, or learning its name later leaves
its key and every relationship to it unchanged. Neither carries `alternateName`. A Cloud Account
billed to another payer or organization is the same Cloud Account with a different `within`.

Continuity applies to established identities carried through edits and imports. It does not imply
equivalence of entities independently discovered under different identifying names, nor automatic
merging by a matching name or alternate name. Installation-local identifiers and storage mechanisms
are outside the contract.

A Core Infrastructure for another target, a Deployed Instance in another Scope or on another
cluster, a State at another address, a Component at another path, and an Identity or Cloud Account
with another provider identifier are each another entity. One that no longer exists is invalidated,
and nothing of it is carried to another. Where the provider's identifier is built from a name, as a
role's is, changing that name changes the identifier: what the provider then reports is another
Identity, and neither is an alias of the other. One deleted and created again under the same
identifier has the same key, and whether the policies that named it still apply is a read of the
provider. An implementation never rekeys or merges two such entities under the rename rule.

A Repository is the one exception, because the same Repository can come to be at another remote (see
*Identity and keys*). Another access spelling or transport for the same canonical remote changes
nothing.

[Portable rename conformance scenarios](../conformance/rename-continuity.md) specify before/after
and import/export checks for Application, Component, Environment, Deployed Instance, Repository,
Core Infrastructure, Identity, and Cloud Account.

### Relation details and serialization

**A detail is keyed by the relation it reifies**, meaning its source's key, the relation, and its
target's key, and, where one relation can have several details, by what tells them apart: the job
for a `triggers`, `deploys`, `updates`, `builds`, `deliversTo`, `runsAs`, or `restoresFrom`, the
secret path for a `readsSecretsFrom`, the path and field for a `configuredIn`, and the copy kind and
what configures it, with its job, where it has one, for a `copiedTo`. An `observedBy`, `runsIn`, or
`pullsFrom` has at most one detail. A detail is named by an identifier derived from its key, never a
blank node, so two graphs that say the same thing about one relation merge into one detail.

**An individual's identifier is relative: its kind and key, resolved under a base.** For example
`environment/shop/prod`. A serialization sets `@base`, and how an
implementation chooses its base is its own. Two graphs of one estate merge by kind and key with no
identifier rewritten, because keys are derived and the base is a prefix.

## 7. Constraints

**No Deployed Instance or Deployed Resource is for two things, so Environments never overlap.** A
Deployed Instance is in exactly one Scope and one place, by its key. A Deployed Resource is
`provisionedFor` at most one of an Environment, a Core Infrastructure, an Application, or a Deployed
Instance; one provisioned for an Application is in no Environment. Use across Environments is
`connectsTo` or `attachedTo`, never shared membership, and either from one Environment into another
is a gap worth surfacing. A resource for nothing the estate can name is a gap, not an error.

Further constraints, each to be stated as a SHACL shape. The ones about details are checked today as
SPARQL 1.2 queries, until SHACL 1.2 is published:

- A detail is named by an identifier derived from its key, never a blank node.
- A detail reifies exactly one relation, that relation carries data, and it is asserted.
- A relation's data is on a detail of that relation: a `job` is on a `triggers`, `deploys`,
  `updates`, `builds`, `deliversTo`, `runsAs`, or `restoresFrom`, or on a `copiedTo` a Pipeline
  configures, never on a `readsSecretsFrom`.
- Every `copiedTo` has a Copy, and every Copy carries its `copyKind`.
- A Copy carries a `job` exactly when a Pipeline is what it is `configuredBy`.
- A source a Restore `restoresCopyOf` is `copiedTo` the holder its `restoresFrom` ends at, or is
  that holder and carries `managedBackup` `true`; one that is neither is a warning, because the
  job's definition is evidence of its own and the copy may be configured in a repository not read.
  No check states this warning yet.
- A Deployed Instance is `instantiatedFrom` at most one Component of each kind, and only of kind
  `code`, `kubernetes`, or `helm`.
- Every Component has exactly one `sourceKind` and is `implementedIn` exactly one
  Repository, and nothing else is `implementedIn` one.
- Only a Component of kind `code` is the target of a `builds`. Only a Component of another kind is
  the target of a `partOf`, and only one of kind `terraform`, `cloudformation`, `cdk`, or `pulumi`
  of an `appliedFrom`.
- A State's `sourceKind` is `terraform`, `cloudformation`, or `pulumi`, and no Declared Resource's
  is `code`.
- A Declared Resource is `partOf` exactly one Component, whose `sourceKind` it carries. Only a
  Pipeline or a Core Infrastructure is `declaredIn` a Repository.
- A Component has exactly one `componentPath`, and a State exactly one `recordAddress`: each is part
  of its key.
- A State and a Declared Resource each have exactly one `sourceKind`.
- Only a Pipeline or a Deployed Instance `deploys` anything.
- A State is `appliedFrom` at most one Component; one with none is not an error.
- An Environment has exactly one asserted Application.
- `ownedBy` targets only a Team.
- A `readsSecretsFrom` carries no secret value, and no key carries one.
- A Deployed Resource has at most one `declaredAs` with no `prov:invalidatedAtTime`, and at most
  one `trackedBy` with no `prov:invalidatedAtTime`.
- Only a Deployed Resource is `provisionedFor` anything, and at most one thing. Only a Declared
  Resource is `declaredFor` anything, and only an Application, an Environment, or a Core
  Infrastructure.
- A Deployed Instance is `deployedInto` exactly one Scope and has at most one `runsOn` with no
  `prov:invalidatedAtTime`. No two with one Scope and one name have the same `runsOn`.
- Nothing but a `declaredAs` runs from what is real to a Declared Resource, and no relation joins
  one Declared Resource to another. Beside its Component and what it is `declaredFor`, a Declared
  Resource is joined to nothing, and is `within` nothing.
- Only a Pipeline `updates` anything, and only a State.
- `connectsTo` runs only from a Deployed Instance, and `attachedTo` only from a Deployed Resource.
- `runsOn` ends only at a Deployed Resource or an External System, and at an External System only
  where its provider is `on-premises`. `recordedIn` ends only at a Deployed Resource or an External
  System. A `deployTarget` is a string carried as written.
- Nothing is `copiedTo` itself.
- Only a Deployed Instance, a Deployed Resource, or a Pipeline `runsAs` anything, and only an
  Identity.
- Only an Identity `trusts` anything, and only a Repository, another Identity, or a Deployed
  Resource.
- Only a Pipeline `runsIn` anything, and no Pipeline is `observedBy` anything.
- No Declared Resource is `observedBy` anything, and nothing is `observedBy` one.
- Only a Declared or Deployed Resource carries `managedBackup`, at most one boolean value.
- A State has at most one `recordedIn` with no `prov:invalidatedAtTime`.
- Only a Deployed Resource or an Identity is `declaredAs` anything, and what it is `declaredAs` is a
  Declared Resource. An Identity has at most one with no `prov:invalidatedAtTime`.
- A Workstation Identity, an `assumes`, and an `actsOn` are in no graph that leaves the workstation
  holding them.
- No individual `prov:Person` appears in an estate graph.
- Only a Declared or Deployed Resource carries `networkRole`, `region`, `zone`, or `accountZone`,
  and at most one `networkRole`.
- A Deployed Resource carries only values of those four that the Declared Resource it is
  `declaredAs` carries, where that carries any.
- An Identity or a Cloud Account is `within` only a Cloud Account. An Identity that exists only
  inside a cluster is `within` nothing, and its key names the cluster.
- A resource whose role is `subnet` is `within` at most one resource whose role is `network`.
- A Deployed Resource that carries an `accountZone` is `within` a Cloud Account, directly or through
  what it is `within`; one that is not is a warning, because its zone cannot be compared.
- What a `restoresFrom` ends at holds a copy: it is the target of a `copiedTo`, or it or the block
  it is `declaredAs` carries `managedBackup` `true`, its own taken before the block's. One that does
  neither is a warning, because the copy it restores is not recorded.
- Only an Environment carries `environmentTier`, at most one, from its listed values.
- Only Application, Component, Environment, Deployed Instance, or Team carries `alternateName`.
  Alternate names are strings; on Application, Component, Environment, and Deployed Instance they
  are nonblank.
  Repeated identical values denote one RDF fact.
- A Core Infrastructure carries at most one descriptive `name`, a nonblank string when known.
  An unknown name is absent, not an empty string or a literal null.

The constraints on networks, copies, environment tiers, identity declarations, Components and
States, and names are stated in [`ontology/estate-shapes.ttl`](../../ontology/estate-shapes.ttl).

## 8. Provenance

Provenance uses PROV-O directly, under the `prov:` prefix. A fact `prov:wasDerivedFrom` each
citation; a scan is a `prov:Activity` that generated it; a confirmation `prov:wasAttributedTo` the
`prov:Agent` that made it; `prov:generatedAtTime` is its as-of; `prov:invalidatedAtTime` is when a
fact that was true stopped being so, such as a Deployed Resource that no longer exists, or a fact
pinned to a commit that became unreachable. A fact is never rewritten to say it no longer holds.

A scan records what it looked at: it `prov:used` each repository it read, at the commit it read,
and each other source it read, such as a provisioning tool's record or a provider's report, as of
when it read it.
That is what tells "not recorded", where nothing that would show a thing was read, from "looked and
not found", where it was read and the thing is not there. An answer about something the estate
does not hold says which.

**An empty answer says whether it means none or not known.** It means none only where every source
that would show one was read, and the list of those sources is known to be complete, from a source
that lists them all or from a practitioner's confirmation. Otherwise it names what was not read, or
says that the estate's sources do not record it.

## 9. Cost

Cost adds no terms. Cost rows are not in the estate. A row lands on a Deployed Resource by its
provider's full name and climbs to what the resource is for; a charge that belongs to no resource (a
commitment, support, a credit, tax) lands on the Cloud Account billed for it. A row for a resource
that is for nothing the estate can name is still a Deployed Resource, reported by the provider's
billing: its cost stays on the Cloud Account it is `within` and is reported as unattributed, never
guessed.  Cost climbs two ways that answer different questions: by place, Instance to Environment to
Application, "what does checkout's prod cost", or Instance to Core Infrastructure for software the
platform installs; by software, Instance to Component, "what does `auth-svc` cost everywhere". A
resource for an Application is in no Environment's cost: it joins the climb at the Application. A
tag, or a controller's tag, is evidence for a relation the model already has. How cost shared
through Core Infrastructure is split is decided downstream: the estate serves what each thing is
provisioned for and its owner. A Deployed Resource `declaredAs` nothing still climbs to what it is
for.

`declaredAs` is not how cost is attributed but how a change reaches it: the Declared Resources a
change to the code touches, and the Deployed Resources `declaredAs` them, are the spend the change
could affect. A change to a block with no Deployed Resource yet is new spend of unknown size.

## 10. Testing the model

**Competency questions are the test.** There is no ground truth an ontology is correct against: it
is correct to the extent the questions it claims are answerable, and complete to the extent the
questions that matter are on the list. Each question in
[competency-questions.md](../competency-questions.md) is written as what it starts with, the walk
from there, what the estate returns, the last mile, and what makes the answer the same for everyone,
and will run as a query over worked estates. A question whose last mile is a search fails.

**Worked estates** test the model against estates other than the one it was drawn from. The failure
signal is a fact that has to be forced in, the sentence "a Component too, if we need it": wherever
it is said, the model is wrong there.

Rename continuity also requires checks across graph transitions. Two individually valid snapshots
can still describe an incorrect rekey. The [portable scenarios](../conformance/rename-continuity.md)
state semantic expectations without prescribing a test runner or implementation storage.
[Shared-class wire mappings](../spec/shared-class-wire-mapping.md) state the names and aliases
mapping and the boundary of repository-property compatibility.

## 11. Evolution

Every term is `draft` until the first published version, and a draft term may be renamed or
removed. After publication a term is `stable`: it is added and never removed or repurposed, and one
that turns out wrong is marked `owl:deprecated` with a pointer to its replacement. `owl:versionInfo`
carries a version; the namespace never carries one and never moves. The first published version
waits for RDF 1.2 to become a W3C Recommendation, so that nothing this specification depends on
changes after its terms are stable.

## Appendix: rationale

**OWL for the vocabulary, SHACL for constraints.** OWL states classes, properties, domain, range,
subclass, inverses, and keys, and it is what the industry reads a model in. It cannot state
"provisioned for at most one thing" or "no value on a secret reference"; SHACL can, and validating
an estate graph against shapes makes the specification checkable by anyone. Rejected: a
programming-language schema, which speaks to nobody outside one codebase; LinkML, which adds a
generator between the model and OWL for a model this size; prose alone, because nothing checks a
description.

**RDF 1.2 reifiers for a relation's data, rather than qualified details.** RDF 1.1 can put data on a
relation only through a separate resource that repeats the relation's target, PROV-O's
qualification pattern, which then needs a rule that the two agree. A reifier is bound to the triple
it describes, so the target cannot disagree, and several reifiers of one triple are part of the
model. The cost is that RDF 1.2 is newer than the tools most estates already use; the W3C's RDF 1.2
Interoperability note gives a lossless translation to RDF 1.1 for any tool that needs one.

**How a placement was resolved is provenance, not a property.** An earlier draft gave `placedUnder`
and `instantiatedFrom` a placement origin, a name match or an operator's choice. It was rejected:
how a fact came to be is what PROV-O states for every fact, a private two-value copy of it on two
relations would say it for those alone, and the graph holds only what has been confirmed.

**When a fact stopped holding is provenance, not a status.** An earlier draft gave the link from a
declaration to its live identifier a status, `current` or `former`. It was rejected: a status goes
stale when the source moves on and has to be rewritten, while `prov:invalidatedAtTime` is written
once and says when, which is what attributing an older cost row needs.

**`connectsTo` and `attachedTo` are two relations.** An Instance calls a database, and a cluster
sits on a subnet: the first is what a workload depends on, the second how the infrastructure is
wired. An earlier draft had one relation for both, so what connects to a thing mixed its callers
with its plumbing, and a reader had to tell them apart by class.

**`connectsTo` rather than `dependsOn`.** The relation is read from connection strings, hostnames,
and service references, and "connects to" says exactly that. "Depends on" claims the connection is
critical, which the estate does not know, invites dependencies no configuration shows, and in
Terraform and Compose means apply or startup order. It is kept as an alias. The credential relation,
once `connectedVia`, is `accessedAs`, beside `runsAs`, so the two names do not collide.

**Platform software is in a Scope, not an Application.** An ingress controller or a CI runner a
platform's cluster declaration installs is software with versions, deploys, and connections, so it
is a Deployed Instance. Its Scope is the Core Infrastructure that installs it. Rejected: treating it
as a Declared Resource, which puts software in the resource class; and a "platform" Application,
whose Environments would be a fiction.

**A declared value is stored with its pin.** Reading the field at the pinned commit gives the value,
so storing it was once excluded. But a value copied at a pinned commit never goes stale, it survives
the commit being lost, and a reader without it tends to substitute the repository's latest commit
for what was declared. It changes with every deploy, which is why it may be held outside what a
person reviews: a value that would otherwise ask for a review on every scan is refreshed instead,
and it is still the value at its pin.

**An Application has no Repository of its own.** Code belongs to Components, whether one is a whole
application or one service of it. Rejected: `implementedIn` from an Application, which repeats what
its Components say, or names one Repository where they are in several.

**Scope and Runtime rather than Logical and Deployed.** Environment is not something that
runs, and Core Infrastructure is not something deployed. A grouping named for meaning but populated
by whichever relation needed a union drifts from its name.

**Deployed Instance rather than Service Instance or Instance.** "Service Instance" reads wrong for a
monolith or a database. "Instance" alone collides with a virtual machine instance and with
OpenTelemetry's `service.instance.id`, which is one replica. "Deployed" is what the evidence shows,
where "running" is a live fact the estate never holds.

**Component rather than Service.** "Service" already names a cluster object, a provider's container
product, and a hosted product, and it suggests something that runs, which a library never does. A
class for deployables alone left libraries out, so nothing could answer what is impacted when one
changes. The Repository alone is too coarse: one that holds `checkout` and `catalog` could not say
that `checkout` in dev and `checkout` in prod are the same software. Public packages are left out,
because dependency tools already cover them. What is given up is telling apart two programs built
from one path, such as an API and a worker.

**Infrastructure code is a Component, and the record of applying it is a State.** A root, a module,
and a chart are code like any other, and a change to one is traced the same way. An earlier draft
had one class for a root applied with one configuration, which joined the code to the applied thing:
one root applied for two targets was two of them, and the code itself was nowhere. The word it used,
"stack", names the applied thing in more than one tool, so it names neither class here.

**A Component, a State, and a Team are keyed by where or what they are now.** Two readers of one
estate see the same path, address, or name whenever they read it, so they derive the same key with
nothing to agree on first. A name is not unique in a Repository, and a path is, for one kind.
Rejected: the path, address, or name first recorded, which gives two readers two keys when one reads
earlier than the other, and gives one key to two things when a place is used again; and either of
those with the commit that began it, which rests on every reader tracing a history the same way, and
which a State and a Team have none of. What is given up is that code put in another folder is not
followed there, and what a person confirmed of it is confirmed again. A Repository is followed,
because the git host itself says that one remote is now the other, and every key in it would change
otherwise.

**A State's key holds no Component.** A record may be known before its code, or have no code in the
estate. With the Component in the key, one record would have two identities across the moment its
code is found.

**Which Components an Application is made of is derived.** They follow from what its Instances are
instantiated from, what its States were applied from, and what declares the resources that are for
it. A stored membership would repeat that and could disagree with it.

**The owner a code owners file gives is not stored.** The file is in a known place and is one read,
so a stored copy is a reading that goes stale. An owner a practitioner or a catalog states is in no
file the Component points at, so it is stored.

**A repository's contents are its Components and Pipelines.** An earlier draft gave a Repository
booleans for whether it held software, infrastructure as code, or CI/CD definitions. What is
recorded in it says so, and a Repository read and found to hold none is a scan's record.

**Identity is not a resource, declared or deployed; its declaration is.** As a subclass it would
need exceptions to both the provisioned-for-one-thing rule and the undeclared-is-a-gap rule on the
day it landed, and it could not hold identities that live in no cloud account. Holding the
declaration as the Identity itself was rejected too: an Identity needs its provider's identifier, so
a declared role whose identifier is computed from a value no file sets, which is usual for the roles
a pipeline assumes, would not be in the graph at all. So the declaration is a Declared Resource,
like any other, and the principal is an Identity `declaredAs` it.

**An Identity is keyed by the form policies are written in.** The estate reads trust and access from
written policies and from the files that declare them, so that form is the one its sources most
often carry, and one built from a name and an account is known before anything is applied. Rejected:
leaving implementations to agree on a form, which gives them no way to; and the identifier a
provider assigns internally where policies take a name too, which exists only after the principal
does and appears in few files. What is given up is telling apart a principal and another created
later under the same name.

**An Identity's declaration is its `declaredAs`, not its `declaredIn`.** `declaredIn` is
containment: the Repository is part of the child's key, so it has exactly one. An Identity is keyed
by its provider's identifier, independent of where it is declared, and many Identities have no
declaration at all. Widening `declaredIn` to Identity would give it two meanings, part of the key
for some classes and optional provenance for one, and every reader that derives a key from it would
need an exception. `declaredAs` ends at the Declared Resource rather than the Repository, so the
Repository, what it is provisioned for, its owner, and what applies the declaration are reached as
they are for any resource, and an Identity needs no `provisionedFor` of its own.

**One relation joins a real thing to its code.** A database and a role are each made by a block, and
the question "where is this declared" is the same for both. Rejected: a relation of its own for an
Identity, named for how the join is found, by resolving an identifier. How a fact was established is
its provenance, not its meaning.

**Trust is the Identity's, never its declaration's.** What trusts is the principal, not the block
that declares it, and one block may declare a principal for each target with a different policy.
What is given up is a trust recorded for a declared role not matched to a real one, so an answer
about what a compromised repository reaches lists those roles apart, each with its cited policy.

**A Workstation Identity is in the vocabulary, and in no exchanged graph.** Which credential to
activate to operate a thing ends at a credential only that workstation holds. Left outside the
vocabulary, each implementation would hold it in a form of its own, joined to the estate by a
matching name. It is a credential, not a person, and the one thing the estate may hold that
identifies a practitioner: what it holds is that practitioner's own, on their own workstation, only
a source the estate shares establishes the Identity it `assumes`, and a graph that leaves the
workstation never carries it. Rejected: keying it by the command that activates it, which splits one
credential across every way it is invoked and can carry a secret in its arguments.

**A credential is reached by what it acts on, not only by what it assumes.** The credentials
practitioners hold most include sign-ins as their own user accounts, whose principal is a person and
so never in the estate; a route through `assumes` alone leaves them unreachable. `actsOn` reaches
them through the account or cluster they point at, which their configuration states and the estate
already holds, without an Identity for who signed in. It also tells apart credentials an
Environment's Identities cannot: the credential for a workload in a cluster is the cluster's
context, not the profile that signs in to the cluster's account. Rejected: answering per
Environment, which returns every credential the Environment's accounts accept and leaves the agent
to choose among them by search.

**A link's far side is an External System, not a class of its own.** What a dedicated link lands on,
or a hosted API a workload calls, is referenced and provisioned by nothing in the estate, which is
what External System already means. A class for interconnection points would describe someone else's
network, which is outside the estate. For the same reason `connectsTo` and `attachedTo` end at an
External System and never run from one.

**People reach an account, not an Environment.** The login depends on the account a thing is in, and
one Environment can span several, so an Identity recorded for the Environment left a reader to
choose among them. From a resource, the account is known, and its Identities follow. It is a second
fact beside the Identity's own `within`, because one Identity is commonly used to operate accounts
other than the one it lives in. What it may do there is not recorded: it changes outside any
repository, and the account is the handle a reader lists it from.

**An `accessedAs` waits for its Identity.** A repository more often names the profile or the account
operators sign in with than the Identity behind it. Rejected: an Access reifying no relation, which
is not a detail. A name or an account with no Identity is treated as an identifier that still names
a variable: it is not in the graph, and what an implementation holds while it waits is its own.

**Cloud Account is not a resource, declared or deployed.** Nothing runs in it; what makes it matter
is what it holds.

**Core Infrastructure is not an Application.** A tenant is not an Application's Environment, and
Application should keep meaning something that delivers value.

**Declared Resource rather than Cloud Resource.** The class is keyed by its declaration, and the
declaration is what practitioners expect, not what exists: "cloud resource" reads as something
confirmed to be running, which no reading of a repository can show, and it misnames a Kubernetes
object a manifest declares. "Cloud resource" is kept as an alias of Deployed Resource, whose
meaning it fits, and the bare "resource", which fits both classes, is no alias of either.

**Declared Resource and Deployed Resource are two classes, joined by `declaredAs`.** An earlier
draft bound a declaration to its live id with an alias, a value on the Declared Resource. It was
rejected: one declaration is deployed as many resources, such as a module call as every resource
inside the module, so the one subnet or NAT gateway a network question turns on could not be the end
of a relation; and something deployed with no declaration had nowhere to be but outside the graph,
seen only as cost rows that matched nothing. Rejected too: one class keyed by its declaration where
it has one and its provider id where it has none, which gives the class two keys and the same
database two identities across the moment its declaration is found.

**A Declared Resource is keyed by its declaration, not its provider id.** For most resources the
provider id exists only after apply, so two readings could never agree on it. The folder is in the
key because two roots in one Repository may each declare a block of the same name.

**A Declared Resource is the block, not each instance it creates.** Which instances a block with
`count` or `for_each` creates is computed, from variables, data sources, and the outputs of other
resources, by the provisioning tool when it applies the root. Reading the files cannot reproduce
that computation in general: a key set from a data source or another resource's output is unknown
until apply. Keyed by instance, such a block would declare nothing until its keys were guessed, and
two readings would agree on a key only where both guessed alike. Keyed by the block, the key is
written in the file, and the tool's own record names each instance it made, as a Deployed Resource
`declaredAs` the block. A question about one instance, such as which workload reads this secret or
what fails if this subnet goes, names something made, and ends at its Deployed Resource, as any
reference to what was made does (see *Declaration and deployment*); removing one instance is a
Deployed Resource no longer reported. A reference from one declaration to one instance of another,
such as `subnet.private["a"].id`, is in the file and is no relation; the attachment it leads to is
between the Deployed Resources. Rejected: the instance address, which makes the estate evaluate what
the provisioning tool evaluates, for the reasons above; and the instance address where the keys are
literal in the file, which gives one class two key forms depending on how a block's keys are
written.

**What a resource is for is defined, and how it is found is not.** The four meanings and their order
are what two implementations must share to put one resource's cost in one place. Which files show
it, and when to ask, are an implementation's own. Shared code comes first because whom the code is
kept for is one fact about the Component, so a platform's cluster is not an Application's while only
that Application runs on it.

**A State is a class, not a role of Core Infrastructure.** Core Infrastructure answers what shared
infrastructure is for; a State answers what one application of a Component made. Rejected: one Core
Infrastructure for every root, which splits a platform into many pieces; and the record's location
on each resource, which repeats one location and lets them disagree.

**A record's address is carried as the tool writes it, once.** Each tool, and each place a tool can
keep its record, has its own form of location. Naming those forms would make the vocabulary a
catalog of tools and storage products. The estate holds the connection, the State to its record's
holder, and the address as written, which the reader, who knows the tool, reads. Rejected: the place
within the holder on `recordedIn` as well, which repeats part of the address and could disagree with
it.

**A record kept where it was applied is not in the estate.** Recording the machine would identify a
workstation and, through it, a person. A State is keyed by an address every reader agrees on, and
such a record has none, so two machines' records could not be told apart or merged in a shared
graph. Rejected: a State with no address, which no other reader could use; and a mark on the
Component that its record is kept this way, which is read from the Component's own files.

**An owner is a Team, and a resource reaches its owner through what it is provisioned for.**
Practitioners mean a team when they say "owner"; using the word for what `provisionedFor` names
would answer "who owns this database" with an Environment. What a thing is provisioned for is at
most one; an owner is read only from evidence that names a Team, and is often missing. Joining them
gives every resource an owner wherever what it is for has one, without a Team on every resource. Who
maintains a declaration is a third answer because maintaining a declaration and answering for what
it makes are different work. Rejected: a noun for what `provisionedFor` names, such as "home" or
"parent", which each read as something else; and use by another Application as what a thing is for,
which moves a database's cost to that Application the day one of its services first connects to it.
Within one Environment, use by a second Instance does move it, from the one to the Environment,
because it is then shared.

**Code is declared for something, and a real thing is provisioned for it.** One word for both said
that a block of code is provisioned, and let a block be for one running Instance when it is applied
in several places. Rejected: one relation with a rule about which ends go together, which a reader
of the vocabulary does not see.

**Each resource says what it is for, and its State does not.** A State is a tool's record, and what
is in one is how a team split its code, not whom each thing serves: one root may hold dev and prod,
or a platform and an application. Rejected: a State provisioned for one thing, with all it lists for
that one, which is said once for many resources but leaves every resource of a mixed State without
an answer; and a boundary inside a State, such as a module call, which needs a reading of what that
call is for.

**A resource is `trackedBy` its State.** An earlier draft said `madeBy`. A State is a record and
makes nothing: the run that updates it does, and a resource imported into it was made by neither.

**A State is infrastructure code's record, and software deployed is an Instance.** The two answer
different questions: what did this code create, and what is deployed where. A release a cluster
keeps lists the cluster's own objects, not what a provider made, so it answers the second.

**One deployment in one place is one Instance.** With one Instance on several clusters, a version, a
connection, and a job could not be said of the cluster they hold for. How many there are in prod is
still a count of what is `deployedInto` it.

**Where settings come from is read from the job.** The job that deploys an Instance or applies a
State names the files and stores its settings come from, and the job is already reached. Rejected: a
relation from a State to each place its parameters came from, which repeats the job's own file.

**A block and what it made are not walked as one thing.** Walking them as one let an answer ignore
which kind of evidence an estate held, and was safe while each target had a declaration of its own.
With one block for every target it gives dev's network to prod and lets a backup of one database
stand for another's. Rejected: coming down only to what the same State lists, which parts dev from
prod but not the three subnets one block makes.

**Every block is a Declared Resource, a module's among them, and a module call is one too.** A block
is counted once where it is written, never once for every call or target, so no module is evaluated
and a Deployed Resource names the code closest to what made it. The call is what stands for a module
the Repository does not hold.

**What is real is joined to what is real.** An Instance on a Terraform block, or a workload reaching
one, is not something that is so: the block may have made dev's and prod's, one, or none. A relation
left out until its end is known keeps every relation in the estate true, and what is missing is
asked for or found. Rejected: ending at the block until the resource is reported, which fills the
graph with relations a reader has to qualify; and the address a configuration names, carried on the
Instance until it is matched, which adds a term to hold what is one read of the cited file.

**A block's Repository is its Component's.** Every block is in one Component and every Component in
one Repository. Rejected: a relation of its own from the block to the Repository, which repeats the
two and could disagree with them; and that relation instead of `partOf`, which loses which folder of
a Repository the block is in, and with it what applies it and who maintains it.

**A block's references to other blocks are not relations.** Each is in the file the block is cited
in, which a reader opens, and what it leads to is held between the real things. Rejected: a relation
between blocks, which uses for text the word for what reaches, holds a copy of, or trusts what; and
a trust held on the block until its role is known, which names no role anyone can assume.

**An Instance runs on a deployed resource, never on a block of code.** A declaration applied for
several targets is several clusters, and only a deployed one is what an Instance runs on. Until that
one is known, the Instance's `deployTarget` says what the sources support, and the gap is a question
to ask. Rejected: ending at the declaration until the resource is reported, which states that
software runs on code and hides that nobody has said which cluster it is. The target is carried as
written because a deployment names it in its tool's form, such as a kube context, which is not
always the provider's name for the resource. Rejected: a Deployed Resource known only by the name a
deployment gives, whose key would change once the provider's full name is read.

**An Instance is configured in a Repository, not deployed from one.** What is deployed is an
artifact built earlier, and a Pipeline or a controller deploys it. What the Repository holds is the
settings, the version among them. Rejected: treating a file of settings as a Declared Resource,
because it declares nothing and commonly sets values for several Instances.

**The declared version is on `configuredIn`, not `deploys`.** Which version is declared is a fact of
the Repository an Instance's settings are in, whoever applies them. On `deploys` it was missing
wherever a deployment controller rolls out.

**`deploys` and `updates` are two relations.** Rolling software out and applying infrastructure code
are different acts on different things. An earlier draft had one relation that ended at what the
infrastructure was for, which said a Pipeline deploys an Environment, and named every Pipeline of a
Core Infrastructure for each of its resources. A deployment controller is no class of its own: it
has a version, an owner, and a cluster it runs on like any Instance, and a `deploys` from it is what
says it deploys. Rejected: a relation from a Pipeline to the infrastructure code it applies, which
the State it updates and that State's `appliedFrom` already give, and which does not say which
target a job is for.

**`deployedInto` rather than a name with "runs".** Which Scope an Instance belongs to is what its
deployment says, where "runs" is a live fact, and `runsOn` already says where it is.

**A Pipeline `runsIn` its CI system.** An earlier draft used `observedBy`, which is for a tool that
watches a thing: a CI system runs a Pipeline and does not watch it. Rejected: `declaredIn`, which is
where its definition is written, is in its key, and is one.

**One relation for where an Instance runs.** An earlier draft had a second, `providedAs`, for an
Instance that is its resource, such as a serverless function. Every question that used either used
both, and which one applied followed from the resource's type, so the second said nothing the
resource did not.

**A Compose file declares no resources.** An earlier draft gave Compose a source kind, so that each
service, network, and volume was a Declared Resource. Compose starts containers on a host and
manages nothing a provider has an id for, so no Deployed Resource is ever `declaredAs` one, and a
service in it is a workload, which the Deployed Instance already stands for.

**Environments belong to an Application, not the organization.** Organization-level environments
would remove the hierarchy practitioners work in, and what several Applications' environments share
is Core Infrastructure, which the model already has.

**An Environment is not keyed by its cluster, and an Instance is.** A key derived from where it runs
would make prod a different Environment on each cluster. An Instance is one copy in one place, so
the place is part of which one it is. Rejected: the target as a deployment writes it in the key,
which gives one Instance a key for each name its sources use for the cluster, and gives one key to
two whose controllers write the same address.

**A network is a role on a resource, not a class.** A network has the key, the one thing it is
provisioned for, the declaration, the provider id, and the relations of any other resource, and one
module call deploys the network, its subnets, and its gateways together. A Network class would need
a declared and a deployed form, as resources do, and a rule for which a network module call is.
Rejected for the same reason: classes for subnets, connectors, exits, or entries.

**The network role is a listed value, not subclasses or a concept scheme.** Subclasses would put a
role in the class hierarchy, against the rule that a role is not a class, and would have to be
repeated under Declared and Deployed Resource. A SKOS concept scheme allows hierarchy and extension
that five values do not need. A listed value is what `sourceKind` and `environmentTier` already are.

**The network role is stored, though one file shows it.** A resource's type is in the declaration or
report the resource cites, so its role could be read there. A question about networks has to know
the role of every resource along every path before it reads anything, because `attachedTo` joins
many kinds of resource: without the role, a cluster attached to subnets of two networks reads as a
connection between them, and telling it from a peering is a read of every cited file along every
path, which is a search. The role is a classification of a resource's type, as `sourceKind` is of a
declaration's grammar, and a resource of another type is another resource.

**No `placedIn` relation from a workload to a network.** Placement is the resource an Instance
`runsOn`, `attachedTo` a subnet, `within` a network: each step is a cited reference the estate
already holds, and a stored shortcut would go stale whenever one of them changed. The name would
also be read beside `placedUnder`, which says what Application an Environment belongs to.

**No relation from a network to a network through a connector.** A connector is a resource
`attachedTo` both sides, which says the same thing with a node of its own, so a cost row, an owner,
and a declaration can reach it. A relation between the networks would repeat the two attachments.

**No `exitsThrough` relation from a network to its way out.** Which exit a network's traffic takes
is computed across a subnet, its route table, and a gateway, each a cited reference. The result is
a routing reading true at one moment, which belongs in the query that reads the cited routes.

**A hub is counted, and a connector's kind is read.** A hub is a connector many networks attach to;
storing it would store a threshold. Whether a connector is a peering, a transit attachment, a
tunnel, or a dedicated link is its type, one read of its cited declaration, and no walk turns on it.

**Region is a value on a resource, not part of a key, a class, or a reading of the provider id.** A
region is where a resource is, not which one it is. Some providers write the region into a
resource's id and others do not, so reading it from the id gives two readers two answers. A Region
class would be an entity with a name and nothing else. A resource does not change region without
being replaced, so a copied value does not go stale.

**A resource in several regions carries each, not none.** An earlier draft gave a resource at most
one region, and none where its declaration placed it in several. A database or bucket configured
for two regions then had no region at all, and a question about losing a region read it as having
no copy anywhere, an answer that is wrong and looks right. Each region a source names is copied
verbatim, so the set is no reading, and comparing sets by overlap keeps one rule for one value and
for several. Rejected: expanding a provider's multi-region name into its regions, because which
regions it covers is the provider's documentation, read differently by two readers and changed by
the provider; and a separate value for such a name, until a question needs it.

**Two zone values, not one.** At least one provider names zones differently in each account, so a
zone name compared across accounts can match two different zones. One value would leave a reader
guessing which form it holds. A Zone class is rejected for the reason a Region class is, and a
stored mapping from an account's zone names to stable identifiers is rejected because it is the
provider's, one query per account.

**On-premises is a provider, not a kind or a value of its own.** The kind is part of the key, and
a database the organization runs in its own data center is still a database: as a kind,
`on-premises` would give one system two keys. As the provider, it fills the part of the key that a
system no cloud provides would otherwise leave empty, and it already says who runs the system, so a
separate value for who runs it would repeat the key. A subclass for on-premises systems would
repeat it as a class. Where the system has an address, its provider is a value rather than part of
its key, and `on-premises` is that value.

**Backups and replicas are one relation with a kind, not two relations or none.** Both answer
"where else does this data exist", so two relations would make every such walk name both; and they
differ on "what survives a bad delete", a backup does and a replica does not, so one relation with
no kind could not answer it. A listed kind is what `networkRole` and `environmentTier` already are.

**The copy kind is stored, though one file shows it.** For the reason the network role is: a walk
that follows only backups, or only replicas, has to filter before it reads anything, and telling
them apart from the cited declarations along every path is a search.

**Copies a provider keeps for a resource are its setting, not a relation.** A `copiedTo` says where
else data is held, and such copies are nowhere else: they are commonly lost with the account the
resource is `within`. Rejected: the resource `copiedTo` itself, which reads as a second place the
data exists; and an External System for the provider's backup storage, which has no address and no
name a reader could agree on. Rejected too: a value that copies the provider's own backup setting,
which every provider spells differently.

**That a provider keeps backups is stored, though one file shows it.** For the reason the copy kind
is: finding which resources have no backup has to tell them apart before it reads anything, and
opening every resource's settings is a search. Only the yes or no is stored, because no walk turns
on a schedule or a retention, and a value nobody has read is absent, so an unread setting is never
reported as an unprotected resource.

**Restore tests are a relation, not a repository property.** A flag on a repository that it holds
restore tests says where to search, and a last mile that is a search fails; it also cannot say which
copy is tested. What runs a restore is already a Pipeline, a Deployed Resource, or a Deployed
Instance, and the restore job and the copy it restores are commonly declared in different
repositories, so the link between them is a connection no one file holds. It ends at the holder,
with the sources restored on its detail wherever the job names them. Rejected: ending it at the
source with the holder on the detail, which makes "how is this database restored" one hop shorter
but leaves the relation no longer saying what the job reads. Its runs are the CI system's, as a
deployment's are, so the estate holds the pipeline and job they are queried by and never a result.
Rejected: a restore as an entity or an event in the graph, which is the provider's or the CI
system's history.

**An External System with an address is keyed by the address, not by who runs it.** A key is what
independent readings agree on. Every reader of a reference to a host agrees on the host; they do
not all agree on who runs it, since a self-hosted service on rented machines reads as
`on-premises` to one reader, as that cloud's to another, and as unknown to a third. With the
provider in the key, each reading is a different system, and two graphs of one estate cannot merge
it. The address names one system whoever runs it, so the provider moves to a value, where readers
that disagree, or one that does not know, leave the system one entity. Rejected: a provider read
from a list of known hosts, because two readers holding different lists key one system two ways,
and a list that grows rekeys every system it newly covers; and kind and name alone for every
External System, because a system known only by its name, such as a database, needs its provider
to tell it from another of the same kind and name.

**An Environment's tier is confirmed, never inferred.** Production is what a practitioner means by
it, and names disagree: `live`, `prd`, and `main` are production in some estates and not in
others. A tier read from the name would be a reading true until someone named an Environment
differently, so a tier is held only where an agent confirmed it, attributed to that agent. It is on
the Environment, not on each resource, because every runtime thing reaches its Environment through
its key or what it is provisioned for. Rejected: a free-text tier, which two estates spell two ways.

**No criticality term.** How much breaking a thing matters is a judgement over connections the
estate already holds: the Environment's tier, what depends on the thing, whether it is shared Core
Infrastructure. Stored, it would be a verdict computed once and true until any of those changed;
whoever needs it computes it from them when asked. A tier a catalog file declares is a value
copied verbatim from a pinned file, and the estate may carry it as one, cited; it never ranks
anything itself.

### Repository organization

An exclusive monolith, monorepo, service, or none classification mixes software architecture with
repository organization, and one Repository can hold several kinds of thing. How many Components it
holds, and of which kinds, is counted from `implementedIn`, and a stored classification could
disagree with the count.
