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
| **Software** | Application, Service | domain of `implementedIn` |
| **Runtime** | Deployed Instance, Declared Resource, Deployed Resource | domain of `connectsTo` and `copiedTo` |
| **Scope** | Environment, Core Infrastructure | range of `inScope` |

Scope is the named unit runtime things are placed in and provisioned for: an Application's
Environment, or the Core Infrastructure a platform declares. Every other class sits directly under
`estate:Entity`.

**A role is not a class.** Where what a relation points at crosses classes, the relation carries the
role. What a workload reads secrets from may be a Deployed Instance (a self-hosted Vault), a
Declared Resource (a cloud secrets manager), or an External System (a hosted secrets service), so
there is no Secret Store class: the secret stores in an estate are the targets of
`readsSecretsFrom`. An observability tool is the same, through `observedBy`, and so is a backup
store: the holders of copies in an estate are the targets of `copiedTo`. The part a resource plays
in a network is not a class either: it is the resource's `networkRole` (section 5, Networks).

## 4. Classes

### Application

A product or capability that delivers value to its users: a set of Services and the Environments
they are deployed into. Not a single deployable (a Service), and not what it runs on: its Deployed
Instances run on Deployed Resources made by Stacks provisioned for its own Environments, for Core
Infrastructure, for the Application itself across every Environment, such as a Stack holding the
Application's DNS zone, or for one Deployed Instance, where that Instance's deploy applies a Stack
of its own, such as one declaring its queue. An Application needs no repository of its own: in an
estate of services, it is named where it is composed and deployed.

### Service

A deployable unit of software that implements all or part of an Application. The unit itself,
never a running copy of one, so it is the same Service in every Environment. A monolith is an
Application with one Service; a presentation may show the Application alone when it has exactly
one. A Service may be `memberOf` several Applications.

A Service may be **upstream**: deployed from a chart or image nobody in the estate builds, such as
Superset from `apache/superset`. An upstream Service has no `implementedIn` and no `builds`, and is
not incomplete for lacking them. The version of it in an Environment is the chart or image version
read at a pinned commit.

*Aliases:* "the service" (with the contrast that a running copy is a Deployed Instance).

### Environment

A named set of runtime things belonging to one Application, as a practitioner means it: "shop prod"
across whatever clouds, accounts, and clusters it spans. Nothing structural defines it, and each
Application has its own, so shop dev and checkout dev are two Environments. An Environment does not
run; its Deployed Instances do.

A runtime thing is in an Environment in one of two ways. A resource made by a Stack applied for the
Environment, such as a database in a root applied with `envs/dev/`, is for it through that Stack,
which is `provisionedFor` it. A Deployed
Instance deployed into it has the Environment in its key; a file name, a pipeline stage, a tag, or
an account name is the evidence for which Environment that is, confirmed where that evidence is only
a naming convention.

Its `environmentTier` says what kind of context it is, one of `production`, `staging`,
`development`, or `sandbox`, where an agent has confirmed it. It is never read from the
Environment's name: an Environment called `live` may be production and one called `prod-copy` may
not, and no file the estate points at states which. Discovery may propose a tier, and a proposal is
not in the graph until it is confirmed. A Core Infrastructure has none: what it serves is the
Environments that use it.

*Aliases:* "app-env", "the environment", "stage".

### Deployed Instance

One deployment of one Service into one Scope: an Environment, or a Core Infrastructure for software
the platform installs, such as an ingress controller or a CI runner its cluster declaration deploys.
It is `instantiatedFrom` exactly one Service, never an Application, so every question about software
takes one path, from an Instance through its Service to its Application.

### Core Infrastructure

Infrastructure declared outside the declarations of any single Environment, Application, or Service:
a platform team's repository, stack, or module. The test is where the declaration lives, not how
many Environments use it today, so a cluster a shared infrastructure repository declares is Core
Infrastructure while only dev uses it. It is what shared things are for, not a place: Stacks are
provisioned for it, the Deployed Instances of the software it installs are in it, and
it is not the cluster provisioned for it.

Its descriptive `name` may be unknown. Adding or changing it does not change its key, which is
established from its declaration and applied configuration.

*Aliases:* "landing zone".

### Declared Resource

A thing in a cloud or cluster as a declaration states it: a database, a bucket, a load balancer, a
cluster, a function, a registry repository, a secret, a role or a service account. It is for what
the Stack it is `appliedIn` is provisioned for, and is provisioned for nothing of its own. It is
what the declaration says practitioners expect to exist, not a
confirmation that it exists or is running: whether it does is a query to the provider. What a
provider reports was made of it is a Deployed Resource `declaredAs` it. A role or service account a
repository declares is a Declared Resource; the principal something acts as is an Identity
`resolvedFrom` it.

It answers where the code for a thing is, what a change to that code touches, and, through the
Deployed Resources `declaredAs` it, what spend a change could affect. Cost is never attributed
through it: cost climbs from a Deployed Resource through the Stack that made it (see *Cost*).

### Deployed Resource

A thing in a cloud or cluster as it is reported to exist, by a provisioning tool's record of what it
made or by the provider itself, such as in its billing export, as of when it was reported. It is
`madeBy` the Stack whose record reports it, where one does, and `declaredAs` the Declared Resource
whose declaration produced it, and one declaration may be deployed as many: a module call as every
resource inside the module, such as the subnets, route tables, and NAT gateways of a network module,
and a repeated declaration as each element it creates (see *Identity and keys*). It is not a
confirmation that the thing is running now, which is a query to the provider.

It is provisioned for nothing of its own: it is for what the Stack it is `madeBy` is provisioned
for, and its owner is that one's owner. One `declaredAs` nothing is a gap in what the estate has
read of the code, and is still for what its Stack is for. One `madeBy` no Stack, reported only by
the provider, is for nothing: something no Stack the estate knows made, whose cost and failures
belong to nobody the estate can name until a Stack's record reports it.

Not a replica, pod, or task a Deployed Instance's deployment makes, nor the workload object it
deploys: those are live and the provider's, and the Deployed Instance stands for them. Not an
Identity and not a Cloud Account, even where a module creates one: those are keyed by their own
classes.

*Aliases:* "cloud resource".

### Stack

One root of a provisioning tool applied with one configuration: a root module with the variable
files and workspace selected for it, a template applied as a stack the provider holds, a program's
stack, or a Kubernetes overlay. It is what the tool plans and applies as one unit, and it keeps one
record of what it made: a state file, a hosted service's state, the stack the provider holds, or the
objects in a cluster. Every Declared Resource is `appliedIn` exactly one Stack, and what the Stack's
record reports is a Deployed Resource `madeBy` it and `declaredAs` one of them, or a gap.

A Stack is `provisionedFor` exactly one Environment, Core Infrastructure, Application, or Deployed
Instance, read from what applies it (see *Ownership*), and everything it declares and makes is for
that one: nothing inside a Stack is provisioned for anything narrower. A Stack is known from its
root, or only from its record, as when a practitioner supplies a state whose root the estate has
not read (see *Identity and keys*).

Not Core Infrastructure, which is what shared things are provisioned for: a shared root is a Stack
`provisionedFor` a Core Infrastructure, and the two have the same key parts but not the same role.
Not a Pipeline, which applies a Stack by deploying what it is provisioned for. Not its record, which
is where it is `recordedIn`.

*Aliases:* "root", "workspace".

### Identity

Something that acts: the role a deploy job assumes, the role a workload runs as, a service
principal, a managed identity, a permission set people assume, a Kubernetes user. A workload or a
pipeline `runsAs` it; a practitioner reaches an Environment through one the Environment is
`accessedAs`. Not a Declared or Deployed Resource: many identities are provisioned for nothing in
the estate and have no declaration, such as a permission set created in a console, and that is
normal rather than a gap; and some live in no cloud account, such as an identity provider's group or
the OIDC subject a role trusts. The role or service account a repository's files declare is a
Declared Resource, and the Identity is `resolvedFrom` it. Not a Workstation Identity, the credential
one workstation holds for it. Never a human principal: a user account named after a person stays
out.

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

An AWS account, a GCP project, an Azure subscription: the provider-defined unit that Declared
Resources, Deployed Resources, and Identities sit `within`, that credentials are `usedIn`, and that
charges belonging to no resource land on. A place things live, not a thing that runs, so it is not
a Declared or Deployed Resource, and not in Scope, which holds the units a practitioner defines.
Member accounts are `within` the payer or organization they bill to.

*Aliases:* "account", "project", "subscription".

### Repository

A version-controlled store of files. Where things are declared; neither software nor runtime.

Three booleans record what it holds, each independently of the others:

- `hasCode`: software, source code written to run and do work, such as a service, a library, a
  script, or tooling.
- `hasIaC`: infrastructure as code, declarations of what should exist and how it is configured,
  which a tool reads to make the estate match them, such as a Terraform root, a chart or an overlay
  that configures what a cluster runs, or a Kubernetes manifest.
- `hasPipelines`: Pipelines, CI/CD definition files.

The line between software and infrastructure as code is whether a file is run to do work or read
to make the estate match it. A program that runs only to produce declarations, such as a Pulumi or
CDK program, is infrastructure as code; a script that runs to change the estate is software.

Each is an optional, single boolean value on Repository, confirmed and attributed like other facts.
An absent value is unknown, not `false`; incomplete discovery supplies no default. Any of them may
be `false`, as for a Repository holding only infrastructure as code. None is part of the key. They
are data properties from Repository to boolean values, with no aliases or inverse.

These are repository-wide facts, not interpretations of one cited file. Repository `implements`
Application or Service (inverse `implementedIn`) identifies recorded software; how much software a
Repository holds, and how it is organized, is read from those edges, not from a boolean. Missing
edges mean software is not recorded, not that none exists, so their absence does not establish
`hasCode` `false`. A Repository with `hasCode` `false` is confirmed to hold no software, and one
that nonetheless implements something is a warning; one with `hasCode` `true` and nothing
`implementedIn` it holds software no Application or Service records, such as a library or tooling,
or software nobody has recorded yet.
In the same way, the Pipelines recorded as `declaredIn` a Repository do not establish
`hasPipelines`, and a Repository with none recorded may hold definition files no scan read. A
repository of shared CI/CD definitions that other Repositories' Pipelines `triggers` is one with
`hasPipelines` `true`, `hasIaC` `false`, and no software recorded.
`contains` retains its infrastructure meaning as the inverse of `within`.

*Aliases:* "repo".

### Pipeline

A CI/CD definition file, such as a GitHub Actions workflow or a `.gitlab-ci.yml`, contained by its
Repository, with the events it listens for. Every definition file is a Pipeline, whether or not any
of its jobs relates it to anything else. A job is never an entity: it is a discriminator on the
relations out of a Pipeline.

### External System

Something the estate references and nothing in it provisions: a tool a thing is observed by, such as
Datadog or PagerDuty; a hosted destination a Pipeline delivers to, such as npmjs.org or Docker Hub;
or something a runtime thing reaches beyond the estate, such as a hosted API a workload calls or
the interconnection fabric a dedicated link lands on. Anything with a class of its own is not an
External System: a role is an Identity; a cluster, registry repository, or bucket is a Declared
Resource; an account is a Cloud Account; a fabric connection the estate declares is a Declared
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

A group of people who work on part of the estate, named as its sources name it: `@acme/platform` in
`CODEOWNERS`, `group:platform` in a catalog, `team=platform` as a tag, each an alias of one Team. A
Team owns things and contains no one. A Team is the owner of what it is accountable for and of the
repositories it maintains (see *Ownership*).

*Aliases:* "owner".

## 5. Relations

Every relation joins two entities and declares its inverse. Provenance relations read from subject
to context (`implementedIn`, `deployedFrom`, `provisionedFor`); causal relations read from cause to
effect (`triggers`, `deploys`, `deliversTo`).

A relation that carries data of its own, a deployment's job and write location, is stated as the
relation, and the data is put on a **detail**: an RDF 1.2 reifier of that relation's triple. The
relation is the fact: `pipeline deploys instance`. A detail is optional, and one relation may have
several, told apart by their key (section 6). The detail's class names the relation it describes
(`Deployment` for `deploys`); it is how the vocabulary stores a relation's data, and it is not an
entity. In Turtle the annotation syntax states both at once:

```turtle
:deploy-yml estate:deploys :user-svc-prod
    ~ :deploy-yml.deploys.user-svc-prod.deploy-prod
    {| estate:job "deploy-prod" ; estate:writesPath "values-prod.yaml" ; estate:writesField "image.tag" |} .
```

A reifier describes a triple without asserting it, so the relation a detail reifies must be
asserted too; the annotation syntax does this, and section 7 requires it of every estate graph.

| Relation | From | To | Carries |
|---|---|---|---|
| `declaredIn` | Service, Pipeline, Core Infrastructure, Stack, Declared Resource | Repository | |
| `appliedIn` | Declared Resource | Stack | |
| `recordedIn` | Stack | Cloud Account, Declared Resource, Deployed Resource, External System | record location |
| `madeBy` | Deployed Resource | Stack | |
| `resolvedFrom` | Identity | Declared Resource | |
| `declaredAs` | Deployed Resource | Declared Resource | |
| `inScope` | Deployed Instance | Scope | |
| `memberOf` | Service | Application | |
| `implementedIn` | Software | Repository | |
| `placedUnder` | Environment | Application | |
| `instantiatedFrom` | Deployed Instance | Service | |
| `deployedFrom` | Environment, Deployed Instance | Repository | |
| `triggers` | Pipeline | Pipeline | job, variables sent |
| `deploys` | Pipeline | Environment, Core Infrastructure, Application, Deployed Instance | job, pinned write location |
| `builds` | Pipeline | Service | job, tag scheme |
| `deliversTo` | Pipeline | Deployed Instance, Declared Resource, Deployed Resource, External System | job |
| `pullsFrom` | Deployed Instance | Deployed Instance, Declared Resource, Deployed Resource, External System | image reference, pull secret name |
| `provisionedFor` | Stack | Environment, Core Infrastructure, Application, Deployed Instance | |
| `runsOn` | Deployed Instance | Deployed Resource | |
| `within` | Declared Resource, Deployed Resource, Identity, Cloud Account | Cloud Account, Declared Resource, Deployed Resource | |
| `connectsTo` | Runtime | Runtime, External System | |
| `readsSecretsFrom` | Deployed Instance, Pipeline | Deployed Instance, Declared Resource, Deployed Resource, External System | path or name |
| `observedBy` | Deployed Instance, Environment, Pipeline, Declared Resource, Deployed Resource | Deployed Instance, Declared Resource, Deployed Resource, External System | the tool's identifiers |
| `copiedTo` | Runtime | Runtime, External System | copy kind, configuring resource or job, copy regions |
| `restoresFrom` | Pipeline, Runtime | Runtime, External System | job, sources restored |
| `accessedAs` | Environment | Identity | declared credential name, account used in |
| `runsAs` | Deployed Instance, Pipeline | Identity | job |
| `assumes` | Workstation Identity | Identity | |
| `actsOn` | Workstation Identity | Cloud Account, Declared Resource, Deployed Resource | |
| `trusts` | Identity, Declared Resource | Pipeline, Repository, Identity, Declared Resource, Deployed Resource | |
| `ownedBy` | Application, Service, Repository, Core Infrastructure, Cloud Account, Declared Resource, Identity | Team | |

### Containment

`declaredIn` and `inScope` are containment: the parent is part of the child's key, so each has
exactly one. `declaredIn` is the Repository whose files declare a Service, Pipeline, Core
Infrastructure, or Declared Resource; it is not `implementedIn`, the Repository whose code
implements software, and an upstream Service has the first and never the second. `inScope` is the
one Scope a Deployed Instance is deployed into: an Environment, or the Core Infrastructure whose
declaration installs it.

### Identity declarations

`resolvedFrom` runs from an Identity to the Declared Resource whose declaration creates it, where
the estate has read one. An Identity has at most one at a time, and many have none. The join is by
the provider's identifier: a declaration is an Identity's when the identifier it gives, read with
every file it is computed from cited, is the Identity's key. A declaration whose identifier still
names a variable no cited file sets draws no `resolvedFrom` until the value is read, and its
Declared Resource is in the graph meanwhile. A declaration alone establishes no Identity: what
establishes one is a workload or pipeline that acts as it, an Environment reached through it, a
trust policy that names it by its provider identifier, as a role's policy names an identity
provider's group or an OIDC subject, or a report of it, such as a provisioning tool's record, which
gives the identifier and the declaration together. It is not `declaredIn`: an Identity is keyed by
its provider's identifier, so no Repository is part of its key, and an Identity whose declaration
moves to another Repository is the same Identity, its earlier `resolvedFrom` invalidated and never
rewritten, `resolvedFrom` another Declared Resource. The Repository that declares it and what it
is provisioned for are the Declared Resource's, its `declaredIn` and its Stack's `provisionedFor`.

### Declaration and deployment

`declaredAs` runs from a Deployed Resource to the Declared Resource whose declaration produced it,
as whatever reported the Deployed Resource says. It is not `declaredIn`, the Repository whose files
hold a declaration. A Deployed Resource has at most one current `declaredAs`.

A relation that may end at a Declared or a Deployed Resource ends at the one its evidence names. A
reference from one declaration to another, such as an output of a module call, ends at the Declared
Resource. A reference to what was made, such as a hostname or provider id in configuration, or a
reference reported for a Deployed Resource, ends at that Deployed Resource. A walk treats a Declared
Resource and the Deployed Resources `declaredAs` it as one thing, following `declaredAs` both ways,
so an answer does not depend on which kind of evidence an estate holds.

### Stacks and their records

`appliedIn` runs from a Declared Resource to the Stack its declaration is applied in. The Declared
Resource's key holds the Stack's key parts, so it has exactly one, read from the key and never
inferred.

`madeBy` runs from a Deployed Resource to the Stack whose record reports it, read from that record,
so it holds whether or not the code that declares the resource has been read. A Deployed Resource
reported only by the provider, such as a line in a billing export, has none.

`recordedIn` runs from a Stack to what holds its record: the bucket or other resource a state file
is kept in, as a Declared or Deployed Resource; an External System, for a hosted service that keeps
it; the Cloud Account, for a stack the provider holds; or the cluster, for a Kubernetes overlay. Its
Record carries `recordLocation`, the place in that holder as the tool's configuration writes it,
such as a state file's path or a workspace's name, exactly as written and never normalized: the
reader knows the tool and reads it, as with `observedBy`. A location assembled from several files,
such as a backend block in the root and the backend configuration file and workspace the applying
job selects, cites each. A part no cited file sets is not filled in: the relation waits, as any
value computed from unread variables does, until it is read or confirmed.

Every Stack has a record, so a Stack with no current `recordedIn` is a gap: what it made has not
been read, and a resource missing from the estate is "not read", never "not deployed". A Stack whose
root names no shared place for its record keeps it on whatever machine applies it; it carries
`localRecord` `true`, has no `recordedIn`, and is a warning, because no other reader can read what
it made and two machines applying it keep two records that disagree. The machine is never named.
When a Stack's record moves, its old `recordedIn` is invalidated and the new one asserted.

A record's holder is in the estate as any resource is: a state bucket is a Declared Resource of the
Stack that declares it, often a bootstrap Stack of its own. A record often holds secret values, so
whatever can read its holder can read every Stack `recordedIn` it.

### Placement

`placedUnder` and `instantiatedFrom` attach a parent the practitioner's picture has but the evidence
that produced the entity did not assert. Each is resolved by name when either side arrives, or
chosen where names do not settle it. How it was resolved is provenance, as for any fact (section 8):
a match is generated by the activity that made it, and a choice is attributed to the agent that
confirmed it.

### Delivery

`deploys` runs from a Pipeline to anything `provisionedFor` can name: an Environment or Deployed
Instance it deploys into, or the Core Infrastructure or Application whose declarations it applies.
So the Pipeline and job that change a Declared Resource are reached from it through its Stack and
what that is provisioned for. `deploys` carries the job, the variables the job sets, such as one
that selects which component it deploys, and, where the deploy writes a version, the pinned write
location: the repository, path, and field it writes, at the commit it was read at, with the value
declared there. The declared value is the one fact on a relation that changes with every deploy, so
an implementation may hold it as data refreshed at each reading of the pinned location rather than
as part of the fact it asks a person to review, provided it is the value at the commit the location
was read at. `builds` carries the job and the tag scheme, `$CI_COMMIT_SHA` or a version scheme,
which links what is declared in an Environment to the commit it came from; the artifact itself is
not modeled. `triggers` carries the variables one Pipeline sends another. Neither `triggers` nor
`deploys` says whether it runs automatically or on which branch: that is the job's rule, read in the
cited file.

A registry is where build meets runtime. A Pipeline `deliversTo` the image repository it pushes to,
and a Deployed Instance `pullsFrom` the one its manifest's image reference names, with that
reference and the name of any pull secret on the relation. Push and pull meet at the image
repository, a Declared Resource `within` its registry, or at the Deployed Instance that serves a
self-hosted registry. As with secret stores, a registry is a role: the registries in an estate are
the targets of these two relations. Tags, digests, and what was pushed or pulled when are live and
the registry's.

### Where a Deployed Instance runs

`runsOn` is the resource an Instance runs on: a cluster, a virtual machine, a function runtime. It
ends at a Deployed Resource, never at a declaration: a declaration repeated for several regions is
several clusters, and an Instance runs on one of them. The deployment names which, as the kube
context, cluster, or service it targets, and the Instance carries each such target as a
`deployTarget`, exactly as written and cited, wherever the deployment states it: a deploy job, or
the manifest a cluster's agent pulls. `runsOn` is asserted once a Deployed Resource the target names
is reported, by a Stack's record or by the provider; until then the Instance's placement is its
target, not yet seen. A target no cited file sets, such as a variable the CI system holds or the
credentials of the runner that takes the job, is asked, and the answer is a confirmation.

Where a deployment names several resources one inside another, `runsOn` ends at the most specific
Deployed Resource among them. A Kubernetes workload `runsOn` its cluster, because the workload is
not a Deployed Resource; a serverless deployment `runsOn` its function; and a deployment to a
container service the provider gives an id of its own `runsOn` that service, which is `within` its
cluster. So what runs on a cluster is every Instance that `runsOn` it or a resource `within` it.
Whether a resource hosts one Instance or many is read from its type. An Instance's Cloud Account is
derived through `runsOn`, never stored beside it.

A Compose file is evidence for Deployed Instances, as a chart is. Each service it starts is a
Deployed Instance, a database from a public image among them, that `runsOn` the host the file is
started on; what one reaches is a `connectsTo`, read from its configuration. Its networks and
volumes are the host's own and are not in the estate.

### Ownership

An owner is a Team. Three questions are asked of a runtime thing, and each has its own answer:

- **What it is provisioned for**: the Environment, Core Infrastructure, Application, or Deployed
  Instance its Stack is `provisionedFor`. Every Stack is provisioned for exactly one, and what it
  declares and makes is for that one. Cost and failure climb by it.
- **Its owner**, the Team accountable for it: the Team what it is provisioned for is `ownedBy`. A
  database provisioned for checkout's prod Instance is owned by the Team that owns checkout.
- **Who maintains its declaration**: the Team the Repository that declares it is `ownedBy`. It may
  differ from the owner, as when a platform team maintains the repository that declares a database
  another team's service uses, and neither answers for the other.

**What a Stack is provisioned for is read from what applies it.** In order:

1. A Stack applied by the same step that deploys one Deployed Instance, or by a step that names that
   Instance in what it runs: that Instance. A deploy repository whose script for `user-svc` applies
   the root `services/user-svc/infra` and installs `user-svc`'s chart is this case.
2. A Stack whose applied configuration, or the step that applies it, is for one Environment: that
   Environment.
3. A Stack applied once, for no one Environment, in a repository for one Application, such as a
   deploy repository's `app/` declaring the Application's DNS zone, or a repository whose software
   is part of one Application declaring its image registry: that Application.
4. A root in a repository of shared infrastructure, applied for no one Environment: its Core
   Infrastructure.

Where none applies, it is not read: it is asked, and the answer is a confirmation. Nothing inside a
Stack is for anything narrower: a resource one Deployed Instance alone answers for is declared in a
Stack of that Instance's own.

Nothing else establishes what a Stack is for: not a name or a path token, not the account it
applies to, not which workloads use what it makes, and not a tag. A tag that states what a resource
is for, such as a provider's default tags naming an Environment, corroborates what its Stack is
for, and one that disagrees is a warning.

`ownedBy` names a Team and only a Team, from evidence that names a Team as the owner of that thing:
a catalog entry, a team tag, or, for a Repository, a team in its `CODEOWNERS`. `CODEOWNERS` says who
reviews changes to files, so it establishes the owner of the Repository and of nothing the
Repository declares or deploys: a platform team's deploy repository does not make the platform team
the owner of every Application it deploys. A Team it names may be proposed as the owner of an
Application or a Core Infrastructure, and holds only once confirmed. Evidence that names only
individuals, `@jane` in `CODEOWNERS`, establishes no owner. An Environment's owner and a Pipeline's
are derived from their Application and Repository. `ownedBy` on a Declared Resource is stated only
where evidence names a Team for that one resource, and one that disagrees with the owner reached
through what its Stack is provisioned for is a warning. Membership is not ownership: `memberOf` says
which Application a Service is part of, `ownedBy` says whose it is.

### Access

`accessedAs` is a credential a practitioner can hold for deploying or operating an Environment: a
role people assume, or the profile name the repository's scripts pass. It is not the Identity a
pipeline acts as, even where that pipeline deploys the Environment: a role only a pipeline can
assume, or a profile a job writes for itself, is no credential a workstation holds, and it is a
`runsAs`. It is not where the Environment runs, and it is not derivable, because it is read from the
repository's own configuration. An Environment spanning accounts has one per credential. A role
people assume is an Identity; a profile name a repository's scripts pass is not an estate thing but
the team's agreed name for a credential, carried on the relation so that a Workstation Identity held
under that name is a candidate for the Identity.

An Access carries the Cloud Account its credential is `usedIn`, where a repository states it: the
account a profile's checked-in configuration names, or the one a runbook signs operators in to. It
is not the Cloud Account the Identity is `within`, which the Identity states itself: an Identity
`within` a central account `identity-host`, assumed to operate `shop-prod` and `shop-data`, is
accessed as twice, once used in each, and stays `within` `identity-host`. It is not an account the
Environment is in, because an Environment is in none: the credential is used in the account. What
the credential grants there is a read of the provider, never a value on the Access.

An Access describes an `accessedAs`, so it exists only once the Identity is known. A profile name or
an account a repository names, with no Identity it maps to, is not in the graph: as with an
identifier that still names a variable, the fact waits until the Identity is read or confirmed.

`runsAs` is the Identity a workload or a pipeline acts as. A Pipeline's carries the job that acts
as it, one detail per job, because the jobs of one definition file commonly assume different roles,
such as one per Environment, and a question about what a deploy reaches has to follow the job that
deploys.

`trusts` runs from a principal to the Pipeline, Repository, Identity, or resource its trust policy
allows to assume it, read from the declaration; the resource is a federation provider, a Declared
Resource or, where a module creates it, a Deployed Resource, such as a cluster's OIDC provider that
workloads assume roles through. Its subject is the Declared Resource that declares the principal the
policy governs, so that a declared role nothing acts as yet still states what it trusts. That holds
wherever the policy is written: a policy declared apart from its principal, as a separate binding,
is cited as the evidence, and is not the subject. The subject is the Identity instead where the
principal's declaration has not been read, or where one Declared Resource stands for several
principals, as a call to a module the repository does not contain may: each principal's trust is
then stated on its own Identity, and waits for it, so that no two principals share one subject. The
same holds of the target: a policy that names one principal of a Declared Resource standing for
several, as a reference to one output of such a module call does, `trusts` that principal's
Identity, and waits for it, never the shared declaration. A walk from an Identity follows
`resolvedFrom` to reach trust stated on its declaration. A question that starts from a role needs no
relation, because the policy is in the file the declaration cites; a question that starts from a
repository, what it can reach if compromised, would otherwise be a search across every repository
that declares roles. Chained assumption is a multi-hop walk, and at a role whose declaration stands
for one principal it continues from both the declaration and the Identity `resolvedFrom` it, because
one policy may name the declaration and another the Identity for the same principal. Where one
Declared Resource stands for several principals, the walk continues only from the Identity it
reached, so that one principal's reach is never another's. The walk ends at roles and the accounts
they are within: what a role permits is a read of its cited policy, never an effective permission.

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
`runsAs`, whose subject is a workload or a pipeline, and not `accessedAs`, which is read from a
repository and says which Identity an Environment is reached through. Only a source the estate
shares establishes an Identity, so a Workstation Identity whose configuration neither names a
principal nor hands authentication off to a credential that does, such as a sign-in as the
practitioner's own user account, or whose Identity is not in the estate, assumes nothing, and is
reached by what it `actsOn`.

`actsOn` runs from a Workstation Identity to what its configuration points it at: the Cloud Account
a profile signs in to, the project a configuration sets, each subscription a sign-in lists, or the
cluster a context names. A context's namespace is not what it acts on: it is a default any command
can override, and the context reaches every namespace in the cluster its principal is allowed into.
It is read from the credential's own configuration and held only on that workstation, as `assumes`
is. A credential reaches what it acts on and everything `within` that, so a walk from the thing to
be operated, a Declared or Deployed Resource or what a Deployed Instance `runsOn`, up its `within`
chain meets every credential that can be pointed at it, nearest first: a context that acts on a
cluster comes before a profile that acts on the account the cluster is within, because a workload in
the cluster is operated through the cluster's own interface. A credential that acts on several, as a
sign-in that lists several subscriptions does, is activated pointed at the one the walk matched,
never at the default its configuration selects, which may be another. One Environment spans
accounts, clouds, and tools, so the walk starts from the thing, not the Environment. It is not
`usedIn`, which is read from a repository and says where a team's agreed credential is used, and not
`assumes`: a credential that acts on an account says where it points, not that what it acts as holds
any right there, which the provider answers when the credential is used.

The two chain. From an Environment, `accessedAs` leads to the Identity it is reached through, and
`assumedBy`, the inverse of `assumes`, leads from that Identity to the credential this workstation
holds for it; `resolvedFrom` leads from the same Identity to the declaration that creates it. Here
the `platform` repository declares the role `shop-prod-admin`, `shop`'s scripts pass the profile
name `prod-admin` to operate prod, and one workstation holds a profile for the role:

```turtle
:shop-prod estate:accessedAs :role-shop-prod-admin
    ~ :shop-prod.accessedAs.role-shop-prod-admin.shop-prod-account
    {| estate:credentialName "prod-admin" ; estate:usedIn :shop-prod-account |} .
:role-shop-prod-admin estate:within :identity-host ;
    estate:resolvedFrom :platform.role.shop_prod_admin .
:platform.role.shop_prod_admin estate:declaredIn :platform ;
    estate:appliedIn :platform.core .
:platform.core estate:provisionedFor :platform-core .
:workstation.prod-admin estate:assumes :role-shop-prod-admin ;
    estate:actsOn :shop-prod-account .
```

Every statement but the last is read from a repository and is the same for every reader. The last is
held only on the workstation that holds the credential, so "which of my credentials reaches prod" is
answered there and nowhere else, and "where is that role declared, and who owns it" is answered the
same for everyone.

### Reach

`connectsTo` is what an Instance reaches, read from the connection strings, hostnames, environment
variables, and service references in its configuration: a Declared Resource such as a Redis cluster,
or another Instance it calls. A Declared Resource `connectsTo` what its declaration references: a
cluster its subnets and security groups, a load balancer its target group. A Deployed Resource
`connectsTo` what is reported as referenced by it, such as the subnet a NAT gateway was deployed
into, which is how one resource inside a module is reached. That is what deleting a shared resource
breaks. It is cited, never inferred from a name. What a connection means at runtime, sessions,
retries, leader election, is a reading of the manifest the relation cites.

What a runtime thing reaches beyond the estate is an External System: a hosted API in a workload's
configuration, or the interconnection fabric reported as a dedicated link's far side. Resources in
different networks that reach the same External System meet there, which is one way networks in
different clouds connect; the other is one network's resources referencing the other's directly,
such as a tunnel naming its peer. An External System's own connections are not the estate's to
describe, so `connectsTo` never runs from one.

*Aliases:* "depends on".

`readsSecretsFrom` carries the path or name read, never the value. Where the secret is itself
declared, the relation targets that Declared Resource; otherwise it targets the store, with the path
on the relation. What a self-hosted store's outage reaches is a walk back along these relations.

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
is neither end: the Declared Resource of a backup plan apart from the vault it writes to or of a
transfer job between two buckets, the Deployed Instance of a scheduled backup workload, or the
Pipeline whose scheduled job makes the copy, such as a nightly export, with the job on the Copy,
which a Copy carries exactly when a Pipeline configures it. A schedule, a retention, a lag, and
whether a replication is synchronous are reads of the cited declaration.

**A resource that keeps its own copies is `copiedTo` itself.** Where a resource's own declaration
turns on copies the provider keeps for it, such as a managed database's automated backups or a
disk's snapshot schedule, and names no other holder, the resource is the holder: it is `copiedTo`
itself, with the kind its declaration states. It is not an External System, because nothing outside
the estate is referenced, nothing names it, and the copies are commonly lost with the account the
resource is `within`; an External System would read as a copy held beyond it. The regions its
copies are held in are the Copy's `copyRegion`, where the declaration names them, because the
holder's own `region` says where the resource is, not where its copies are. A copy within one
resource that its declaration places in several regions is not a `copiedTo` at all: it is that
resource's several `region` values.

**A missing copy is "not recorded" or "looked and not found", never assumed.** A scan records what
it read (section 8). A copy may be configured outside the source's own declaration, by a backup
plan or a transfer job in another repository, so "looked and not found" holds only for the
repositories read: a resource whose cited declaration was read, with no `copiedTo` from it, keeps
no copy that any repository the estate read declares, and one whose declaration was not read has
no copy recorded. An answer about copies says which, and names the repositories it read.

`restoresFrom` runs from what restores data to the holder it restores from: a Pipeline's restore
job, with the job on the relation, or a scheduled job declared as a resource or deployed as a
Deployed Instance. It is how the restore tests and the recovery path of a copy are found: one job is
commonly both, and which it is reads from the file. `restoresFrom` ends at the holder, because the
holder is what the job reads. The Restore carries `restoresCopyOf` for each source whose copy the
job's definition says it restores. That tells sources apart where the holder keeps copies of
several, such as one bucket holding several databases' exports, and keeps the restore known where
the copy at the holder is not recorded. Without it, the job is a candidate restore for every source
the holder keeps a copy of, and an answer says so rather than crediting it to all of them. The
schedule, the scratch target restored into, and whether the last run passed are not recorded: the
schedule is in the cited file, and runs are the CI system's or the provider's, queried by the
pipeline and job. A restore someone ran by hand, or a drill run from a runbook nothing declares, is
not in the estate.

```turtle
:orders-db estate:copiedTo :orders-db
    ~ :orders-db.copiedTo.orders-db.backup
    {| estate:copyKind "backup" ; estate:copyRegion "region-a" |} .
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

The role is read from the resource's declared or reported type, and for a load balancer from
whether its declaration makes it internet-facing, and is cited like any fact. Most resources have
none: a database, a cluster, a route table, a security group. A module call declared as several
resources with different roles carries none, and its Deployed Resources carry their own. The role
says what part a resource plays, never what it joins: which networks a connector joins is its
`connectsTo`.

A resource that cannot exist outside one network is `within` it: a subnet, a route table, or a
security group in its network. What attaches to a subnet or a network, a cluster, a machine, a
function, a load balancer, or a connector, `connectsTo` it, because an attachment can change while
the resource stays the same.

**Placement.** A Deployed Instance is placed in a network when the resource it `runsOn` `connectsTo`
a subnet `within` that network, or `connectsTo` the network itself where a resource attaches to a
network as a whole. A walk follows `declaredAs` both ways at every step. An Instance with no such
path has no recorded placement: its resource attaches to no network, which is one read of the
resource's cited declaration, or the path has not been read.

**Attachment and connection.** A connector, exit, or entry is attached to a network when either
`connectsTo` the other or something `within` it. Connectors joined by `connectsTo` in either
direction, such as a transit attachment and its hub, form a chain. Two networks are connected when
a chain of connectors joins them without passing through a third network. A path through a third
network is a candidate, because whether that network passes traffic on is a reading of its routes.
A hub is not a role: it is a connector many networks are attached to, counted. A connector whose
chain ends at an External System whose provider is `on-premises` is a hybrid connector. Whether
routes and rules let traffic take a connection is effective reachability, which the estate does
not hold: it is a read of the cited routes and rules, or one query to the provider for routes it
propagates.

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
has no answer, never "the same". A Copy's `copyRegion` is compared with a resource's `region` by
the same rule, under the provider of the copy's holder. Two resources share a zone when, under the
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
Instance a tool knows by an identifier no file declares is a gap. A Pipeline has the relation only
where its CI system knows it by something other than its key: a pipeline in GitHub Actions or GitLab
is known by its repository and path, which its key holds, while a Jenkins job, a CircleCI project,
or a Buildkite pipeline has a name of its own. A Declared or Deployed Resource has the relation
where a tool measures it, such as the traffic a network link or gateway carries, even when the
tool knows it by its provider id, because which tool measures it is not in its key; the
measurement is live and the tool's.

## 6. Identity and keys

**A key is what independent readings agree on, and nothing another repository would have to say
first.** A parent is in a key when two readings of different repositories must agree on it to
produce the same entity; otherwise it is a relation. Nothing infrastructural is in a key: a cluster
or account name would put "cluster" in identifiers read by people who think "prod".

| Class | Key |
|---|---|
| Application | its identifying name at key establishment |
| Environment | its asserted Application name and its identifying name at key establishment |
| Service | the Repository that declares it and its identifying name at key establishment |
| Deployed Instance | its Scope's established key and its deployed name at key establishment |
| Repository | its canonical remote |
| Pipeline | its Repository and its definition path |
| Core Infrastructure | the Repository, the stack, module, or root that declares it, and its applied configuration |
| Stack | the Repository that declares it, a source kind, its root, and its applied configuration; for one known only from its record, the identifier that record carries for itself |
| Declared Resource | the Repository that declares it, a source kind, the declared address, and its root's applied configuration |
| Deployed Resource | its provider and the provider's id for it |
| Identity | its provider and the provider's identifier for it |
| Workstation Identity | whatever lets its implementation activate the same credential again |
| Cloud Account | its provider and the provider's id |
| External System | its kind and its address, where it is reached at one; otherwise its provider, kind, and name |
| Team | its name |

**A Declared Resource is keyed by where it is declared.** The source kind names the address grammar,
as one of `terraform`, `cloudformation`, `cdk`, `pulumi`, or `kubernetes`: a Terraform resource
address in its root module, a CloudFormation stack and logical id, a CDK construct path, a Pulumi
URN, or a Kubernetes manifest path and object. A Kubernetes manifest is how controller-created
resources are declared: a `Service` of type `LoadBalancer` declares a load balancer, a
`PersistentVolumeClaim` a volume, an `Ingress` an application load balancer, a Karpenter `NodePool`
a fleet, a Crossplane managed resource anything.

**A repeated declaration is one Declared Resource.** Where one block creates several resources,
as Terraform's `count` and `for_each` do, the block is the Declared Resource, keyed by the block's
address, such as `secret.workload` or `bucket.archive`. Each element it creates is a Deployed
Resource `declaredAs` it, reported with the instance address the provisioning tool records for it,
such as `secret.workload["checkout"]` or `bucket.archive[0]`. The same holds for a module call with
`count` or `for_each`: every resource inside every element is `declaredAs` the call. The estate
does not evaluate a block's keys or count: which elements an applied configuration creates is the
provisioning tool's to compute and to report. A block whose count is zero in an applied
configuration is still declared there, and nothing is `declaredAs` it.

**A declaration may be a module call, and one root may be applied more than once.** A resource
declared through a module is declared by that call, whatever the module's source: a registry,
another repository, or a directory of the same repository. Its address is the module call's address
in the root, and each resource inside the module is a Deployed Resource `declaredAs` that call.
Nothing in the module is evaluated. A resource inside a module the repository holds is a Declared
Resource of its own, keyed by its address within the call, only where a question needs it before
any record is read, and a Deployed Resource is `declaredAs` the innermost declaration the estate
holds for its address. A change to a module's directory reaches every Stack with a call whose cited
source is that directory. A root
applied once per environment, with a var file, a workspace, a stack, or an overlay, declares a
separate resource for each, so the applied configuration is part of the key of every Declared
Resource and Core Infrastructure it declares: one module call applied with `prod.tfvars` and with
`dev.tfvars` is two clusters, and two Core Infrastructures. The applied configuration is everything
selected for one application of the root, together: its workspace where one other than the default
is selected, every var file and every variable value passed to it (Terraform's `-var-file` and
`-var`) in the order passed, every file or directory merged into the root for that application, such
as a per-Environment directory a wrapper copies in, its stack, or its overlay. A file merged into
only one application declares its resources only in that one. It is part of the key whenever
something is selected, whether the root is applied once or many times, so a key does not change when
a second configuration is added. A variable value is part of it only as a cited file sets it; one
read from a secret, or that no cited file sets, is left out, and no key carries a secret value. A
file the tool loads on every application without being selected, such as Terraform's
`terraform.tfvars` or a `*.auto.tfvars` file, is not part of it; a root applied with nothing
selected has none. A name computed from variables is read with every file it is computed from
cited.

**A Stack known only from its record is keyed by that record.** A record a practitioner supplies,
whose root the estate has not read, still belongs to one Stack. It is keyed by the identifier the
record carries for itself across every write, such as a Terraform state's lineage. When the root is
read and its record carries the same identifier, the two are one Stack, under the key read from the
root.

**Identity and Cloud Account are keyed by their provider identifier**, because it is fixed before
anything is applied: an account id is issued when the account exists, and a role ARN is derivable
from its account and name. A declaration is cited when one exists. A value that still names a
variable, a secret, or a command whose value no cited file sets is not an identifier: the fact
waits until the value is read or confirmed, and is not in the graph until then.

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

Application, Service, Environment, Deployed Instance, and Team carry `alternateName` values. For the
first four classes, a descriptive rename retains the former name as an alternate name, including
through import. Existing provenance is preserved; retaining a former name does not invent a past
asserting agent or timestamp. Core Infrastructure and Repository use `name` without adding
alternate-name support in this amendment.

Continuity applies to established identities carried through edits and imports. It does not imply
equivalence of entities independently discovered under different identifying names, nor automatic
merging by a matching name or alternate name. Installation-local identifiers and storage mechanisms
are outside the contract.

Changing a Repository's actual canonical location, a Core Infrastructure's declaration root or
applied configuration, or a Deployed Instance's Scope is an identifying-input change, not a
descriptive rename. Such changes require separately specified identity-transition treatment or an
explicit refusal. They must not silently rekey or merge entities under the rename rule. Changing a
Repository's access spelling or transport while preserving its canonical remote is not a location
change. This specification adds no automatic migration for identifying-input changes.

[Portable rename conformance scenarios](../conformance/rename-continuity.md) specify before/after
and import/export checks for Application, Service, Environment, Deployed Instance, Repository, and
Core Infrastructure.

### Relation details and serialization

**A detail is keyed by the relation it reifies**, meaning its source's key, the relation, and its
target's key, and, where one relation can have several details, by what tells them apart: the job
for a `triggers`, `deploys`, `builds`, `deliversTo`, `runsAs`, or `restoresFrom`, the secret path
for a `readsSecretsFrom`, the Cloud Account an `accessedAs` is `usedIn`, where it has one, and the
copy kind and what configures it, with its job, where it has one, for a `copiedTo`. An `observedBy`
or `pullsFrom` has at most one detail. A detail is named by an identifier derived from its key,
never a blank node, so two graphs that say the same thing about one relation merge into one detail.

**An individual's identifier is relative: its kind and key, resolved under a base.** For example
`deployed_instance/shop/prod/user-svc`. A serialization sets `@base`, and how an implementation
chooses its base is its own. Two graphs of one estate merge by kind and key with no identifier
rewritten, because keys are derived and the base is a prefix.

## 7. Constraints

**Every Deployed Instance and Stack is for exactly one thing, so Environments never overlap.** A
Deployed Instance is in exactly one Scope, by its key. A Stack is `provisionedFor` exactly one of an
Environment, a Core Infrastructure, an Application, or a Deployed Instance; one provisioned for an
Application is in no Environment. What a Stack declares and makes is for what the Stack is for, and
is provisioned for nothing of its own. Use across Environments is `connectsTo`, never shared
membership, and a `connectsTo` from one Environment into another is a gap worth surfacing. A
Deployed Resource `madeBy` no Stack is for nothing and has no owner, which is a gap, not an
error.

Further constraints, each to be stated as a SHACL shape. The ones about details are checked today as
SPARQL 1.2 queries, until SHACL 1.2 is published:

- A detail is named by an identifier derived from its key, never a blank node.
- A detail reifies exactly one relation, that relation carries data, and it is asserted.
- A relation's data is on a detail of that relation: a `job` is on a `triggers`, `deploys`,
  `builds`, `deliversTo`, `runsAs`, or `restoresFrom`, or on a `copiedTo` a Pipeline configures,
  never on a `readsSecretsFrom`.
- Every `copiedTo` has a Copy, and every Copy carries its `copyKind`.
- A Copy carries a `job` exactly when a Pipeline is what it is `configuredBy`.
- A source a Restore `restoresCopyOf` is `copiedTo` the holder its `restoresFrom` ends at; one that
  is not is a warning, because the job's definition is evidence of its own and the copy may be
  configured in a repository not read. No check states this warning yet.
- A Deployed Instance has at most one `instantiatedFrom`, and its target is a Service.
- An Environment has exactly one asserted Application.
- A Pipeline that `deploys` an Environment or Instance is in one of the Repositories it is
  `deployedFrom`.
- `ownedBy` targets only a Team.
- A `readsSecretsFrom` carries no secret value, and no key carries one.
- A Deployed Resource has at most one `declaredAs` with no `prov:invalidatedAtTime`, and at most
  one `madeBy` with no `prov:invalidatedAtTime`.
- Only a Stack is `provisionedFor` anything.
- `runsOn` ends only at a Deployed Resource. A `deployTarget` is a string carried as written.
- A Declared Resource is `appliedIn` exactly one Stack, whose key parts its own key holds.
- A Stack is `provisionedFor` exactly one Environment, Core Infrastructure, Application, or
  Deployed Instance.
- A Stack has at most one `recordedIn` with no `prov:invalidatedAtTime`, and a Stack with none is a
  gap, not an error.
- A `recordedIn` has a Record, and the Record carries exactly one `recordLocation`.
- Only a Stack carries `localRecord`, at most one boolean value. A Stack that carries
  `localRecord` `true` has no `recordedIn`, and is a warning, because its record is on whatever
  machine applied it.
- Only an Identity is `resolvedFrom`, its target is a Declared Resource, and it has at most one
  `resolvedFrom` with no `prov:invalidatedAtTime`.
- A Workstation Identity, an `assumes`, and an `actsOn` are in no graph that leaves the workstation
  holding them.
- No individual `prov:Person` appears in an estate graph.
- Only a Declared or Deployed Resource carries `networkRole`, `region`, `zone`, or `accountZone`,
  and at most one `networkRole`.
- A Deployed Resource carries only values of those four that the Declared Resource it is
  `declaredAs` carries, where that carries any.
- A resource whose role is `subnet` is `within` at most one resource whose role is `network`.
- A resource that carries an `accountZone` is `within` a Cloud Account, directly or through
  `declaredAs`; one that is not is a warning, because its zone cannot be compared.
- What a `restoresFrom` ends at holds a copy: it is the target of a `copiedTo`, directly or through
  `declaredAs`. One that is not is a warning, because the copy it restores is not recorded.
- Only an Environment carries `environmentTier`, at most one, from its listed values.
- Only a Repository carries `hasCode`, `hasIaC`, or `hasPipelines`, at most one boolean value
  of each.
- A Repository with `hasCode` `false` implements nothing; one that does is a warning, because the
  confirmation and the recorded software disagree.
- Only Application, Service, Environment, Deployed Instance, or Team carries `alternateName`.
  Alternate names are strings; on Application, Service, Environment, and Deployed Instance they
  are nonblank.
  Repeated identical values denote one RDF fact.
- A Core Infrastructure carries at most one descriptive `name`, a nonblank string when known.
  An unknown name is absent, not an empty string or a literal null.

The constraints on networks, copies, environment tiers, identity declarations, repository
properties, local records, and names are stated in
[`ontology/estate-shapes.ttl`](../../ontology/estate-shapes.ttl).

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

## 9. Cost

Cost adds no terms. Cost rows are not in the estate. A row lands on a Deployed Resource by its
provider id and climbs through the Stack it is `madeBy` to what that Stack is provisioned for; a
charge that belongs to no resource (a commitment, support, a credit, tax) lands on the Cloud Account
billed for it. A row for a resource no record the estate read reports is still a Deployed Resource,
reported by the provider's billing: it is `madeBy` no Stack, its cost stays on the Cloud Account it
is `within`, and it is shown as spend no Stack the estate knows made. Cost climbs two ways that
answer different questions: by place, Instance to Environment to Application, "what does checkout's
prod cost", or Instance to Core Infrastructure for software the platform installs; by software,
Instance to Service to Application, "what does `auth-svc` cost everywhere". A resource made by a
Stack provisioned for an Application is in no Environment's cost: it joins the climb at the
Application. They agree for a Service in one Application and differ, correctly, for a shared one. A
tag, or a controller's tag, is evidence for a relation the model already has. How cost shared
through Core Infrastructure is split is decided downstream: the estate serves what each thing is
provisioned for and its owner. A Deployed Resource `declaredAs` nothing still climbs through its
Stack: it is a gap in what the estate has read of the code, not in where its cost goes.

`declaredAs` is not how cost is attributed but how a change reaches it: the Declared Resources a
change to the code touches, and the Deployed Resources `declaredAs` them, are the spend the change
could affect. A change to a block with no Deployed Resource yet is new spend of unknown size.

## 10. Testing the model

**Competency questions are the test.** There is no ground truth an ontology is correct against: it
is correct to the extent the questions it claims are answerable, and complete to the extent the
questions that matter are on the list. Each question in
[competency-questions.md](../competency-questions.md) is written as what the estate returns, the
last mile, and what makes the answer the same for everyone, and will run as a query over worked
estates. A question whose last mile is a search fails.

**Worked estates** test the model against estates other than the one it was drawn from. The failure
signal is a fact that has to be forced in, the sentence "a Service too, if we need it": wherever it
is said, the model is wrong there.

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
"provisioned for exactly one thing" or "no value on a secret reference"; SHACL can, and validating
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

**`connectsTo` rather than `dependsOn`.** The relation is read from connection strings and
references, and "connects to" says exactly that. "Depends on" claims the connection is critical,
which the estate does not know, invites dependencies no configuration shows, and in Terraform and
Compose means apply or startup order. It is kept as an alias. The credential relation, once
`connectedVia`, is `accessedAs`, beside `runsAs`, so the two names do not collide.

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

**Software, Scope, Runtime rather than Logical and Deployed.** Environment is not something that
runs, and Core Infrastructure is not something deployed. A grouping named for meaning but populated
by whichever relation needed a union drifts from its name.

**Deployed Instance rather than Service Instance or Instance.** "Service Instance" reads wrong for a
monolith or a database. "Instance" alone collides with a virtual machine instance and with
OpenTelemetry's `service.instance.id`, which is one replica. "Deployed" is what the evidence shows,
where "running" is a live fact the estate never holds.

**A Deployed Instance is always of a Service.** The alternative, an Instance of the Application
directly when it has no Services, matches how monolith teams speak, but gives every question about
software two paths and needs a rule for which applies; and a monolith that grows a second deployable
would move its existing Instance from Application to Service.

**Identity is not a resource, declared or deployed; its declaration is.** As a subclass it would
need exceptions to both the provisioned-for-one-thing rule and the undeclared-is-a-gap rule on the
day it landed, and it could not hold identities that live in no cloud account. Holding the
declaration as the Identity itself was rejected too: an Identity needs its provider's identifier, so
a declared role whose identifier is computed from a value no file sets, which is usual for the roles
a pipeline assumes, would not be in the graph at all. So the declaration is a Declared Resource,
for what its Stack is provisioned for like any other, and the principal is an Identity
`resolvedFrom` it.

**An Identity's declaration is `resolvedFrom`, not `declaredIn`.** `declaredIn` is containment: the
Repository is part of the child's key, so it has exactly one. An Identity is keyed by its provider's
identifier, independent of where it is declared, and many Identities have no declaration at all.
Widening `declaredIn` to Identity would give it two meanings, part of the key for some classes and
optional provenance for one, and every reader that derives a key from it would need an exception.
`resolvedFrom` ends at the Declared Resource rather than the Repository, so the Repository, what it
is provisioned for, its owner, and what applies the declaration are reached as they are for any
resource, and an Identity needs no `provisionedFor` of its own.

**The join from an Identity is named for resolving, not declaring.** `declaredIn` and `declaredAs`
state what holds of every subject they apply to, and a Deployed Resource with no `declaredAs` is a
gap. An Identity's join holds only where a declaration has been read and its identifier resolved,
and its absence is normal. A name beside those two would read as the same kind of fact.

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

**A link's far side is an External System, not a class of its own.** What a dedicated link lands
on, or a hosted API a workload calls, is referenced and provisioned by nothing in the estate, which
is what External System already means. A class for interconnection points would describe someone
else's network, which is outside the estate. For the same reason `connectsTo` ends at an External
System and never runs from one.

**The account a credential is used in is on its Access, not a `within`.** `within` says where a
thing sits, and an Access is a detail, not a thing: a property's domain holds details or entities,
never both. It is a second fact beside the Identity's own `within`, because one Identity is commonly
used to operate accounts other than the one it lives in, and the account it is used in is the one a
model acts in. What the credential grants there, its policies and role assignments, is not
recorded: it changes outside any repository, and the account is the handle a reader lists it from.

**An Access waits for its Identity.** A repository more often names the profile or the account
operators sign in with than the Identity behind it. Rejected: letting `accessedAs` end at the Cloud
Account where no Identity is known, which links an Environment to an account and reads as where it
runs; and an Access reifying no relation, which is not a detail. A name or an account with no
Identity is treated as an identifier that still names a variable: it is not in the graph, and what
an implementation holds while it waits is its own.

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
provider id exists only after apply, so two readings could never agree on it.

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
such as `subnet.private["a"].id`, ends at the block, which loses which instance it names until a
Deployed Resource is reported. Rejected: the instance address, which makes the estate evaluate
what the provisioning tool evaluates, for the reasons above; and the instance address where the
keys are literal in the file, which gives one class two key forms depending on how a block's keys
are written.

**A Stack is a class, not a role of Core Infrastructure.** Anything resources are provisioned for
may have a root of its own: an Environment, an Application, a Core Infrastructure. Core
Infrastructure answers what a shared declaration is for; a Stack answers what a tool applies and
records as one unit, which every root has. Rejected: the record's location on Core Infrastructure,
which leaves every other root with nowhere to say where its record is; and on each Declared
Resource, which repeats one location on every resource of a root and lets them disagree.

**A record's location is carried as the tool writes it.** Each tool, and each place a tool can keep
its record, has its own form of location. Naming those forms would make the vocabulary a catalog of
tools and storage products. The estate holds the connection, the Stack to its record's holder, and
the location as written, which the reader, who knows the tool, reads.

**A record kept where it was applied is a warning, not a target.** Recording the machine would
identify a workstation and, through it, a person; and a record no other reader can reach is a fault
in the estate worth surfacing, not a place the estate can point at.

**An applied configuration is what is selected, not every file loaded.** The applied configuration
is in a key to tell two applications of one root apart. A file the tool loads on every application,
such as `terraform.tfvars`, is in all of them, so it tells none apart, and putting it in the key
would give a root applied once a key part no reading needs to agree on. What is selected is in the
key even for a root applied once, so that adding a second configuration later does not change the
first's key. Values such a file sets are still read, and the file is cited, wherever a name or other
value is computed from it. Rejected: naming every file loaded, which makes the key depend on the
tool's loading rules rather than on how the root is applied.

**An owner is a Team, and a resource reaches its owner through what it is provisioned for.**
Practitioners mean a team when they say "owner"; using the word for what `provisionedFor` names
would answer "who owns this database" with an Environment. What a thing is provisioned for is
structural, read from what applies its Stack, and is exactly one; an owner is read only from
evidence that names a Team, and is often missing. Joining them gives every resource an owner
wherever what it is for has one, without a Team on every resource. Who maintains a declaration is a
third answer because maintaining a declaration and answering for what it makes are different work.
Rejected: a noun for what `provisionedFor` names, such as "home" or "parent", which each read as
something else; and usage as what a thing is for, which moves a database's cost to another service
the day that service first connects to it.

**Only a Stack is provisioned for something.** A boundary inside a root, such as a module call
made for one service, needs a reading of what that call is for that nothing in the code states, and
gives a second answer that can disagree with the Stack's. What a Stack is for is read from what
applies it, which the repository states; a team that wants a resource charged to one service
declares it in that service's own root. Cost then climbs from a Deployed Resource through the record
that reports it, with no declaration on the way, so it climbs the same whether or not the code has
been read. Rejected: the innermost boundary, which moves cost by a reading of intent; and proposing
what a declaration is for from which workloads use it.

**A module call is one declaration, whatever its source.** Reading every resource inside a module
the repository holds, once for every call that uses it, is the provisioning tool's work done again;
the record reports what each call made. The call, with its source cited, is what a change to the
module reaches, and a resource inside is read only where a question needs it before any record is.

**An Instance runs on what its deployment names, not on a declaration.** A declaration repeated for
several regions is several clusters, and an Instance runs on one; only the deployment says which,
and only a deployed cluster is the one it runs on. The target is carried as written because a
deployment names it in its tool's form, such as a kube context, which is not always the provider's
name for the resource. Rejected: `runsOn` a Declared Resource, which answers "a cluster from this
block" where the question is which cluster; and a Deployed Resource known only by the name a
deployment gives, whose key would change once the provider's id is read.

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

**Nothing infrastructural in a key.** A key derived from the deploy boundary would put "cluster" in
every identifier read by people who think "prod".

**A network is a role on a resource, not a class.** A network has the key, the one thing it is
provisioned for, the declaration, the provider id, and the relations of any other resource, and one
module call deploys the network, its subnets, and its gateways together. A Network class would need
a declared and a deployed form, as resources do, and a rule for which a network module call is.
Rejected for the same reason: classes for subnets, connectors, exits, or entries.

**The network role is a listed value, not subclasses or a concept scheme.** Subclasses would put a
role in the class hierarchy, against the rule that a role is not a class, and would have to be
repeated under Declared and Deployed Resource. A SKOS concept scheme allows hierarchy and extension
that five values do not need. A listed value is what `sourceKind` and `environmentTier` already are.

**The network role is stored, though one file shows it.** A resource's type is in the declaration
or report the resource cites, so its role could be read there. A question about networks has to
know the role of every resource along every path before it reads anything, because `connectsTo`
also carries what workloads reach: without the role, a workload's connection to a database in
another network reads as a connection between the networks, and telling them apart is a read of
every cited file along every path, which is a search. The role is a classification of a resource's
type, as `sourceKind` is of a declaration's grammar, and a resource of another type is another
resource.

**No `placedIn` relation from a workload to a network.** Placement is the resource an Instance
`runsOn`, `connectsTo` a subnet, `within` a network: each step is a cited reference the estate
already holds, and a stored shortcut would go stale whenever one of them changed. The name would
also be read beside `placedUnder`, which says what Application an Environment belongs to.

**No `connects` relation from a network to a network through a connector.** A connector is a
resource that `connectsTo` both sides, which says the same thing with a node of its own, so a cost
row, an owner, and a declaration can reach it. A `connects` edge would repeat `connectsTo` under
another name.

**No `exitsThrough` relation from a network to its way out.** Which exit a network's traffic takes
is computed across a subnet, its route table, and a gateway, each a cited reference. The result is
a routing reading true at one moment, which belongs in the query that reads the cited routes.

**A hub is counted, and a connector's kind is read.** A hub is a connector many networks attach to;
storing it would store a threshold. Whether a connector is a peering, a transit attachment, a
tunnel, or a dedicated link is its type, one read of its cited declaration, and no walk turns on it.

**Region is a value on a resource, not part of a key, a class, or a reading of the provider id.**
Nothing infrastructural is in a key. Some providers write the region into a resource's id and
others do not, so reading it from the id gives two readers two answers. A Region class would be an
entity with a name and nothing else. A resource does not change region without being replaced, so
a copied value does not go stale.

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

**Copies a provider keeps for a resource are held by the resource itself.** Where a declaration
turns on automated backups and names nothing else, the copy still has to be a relation, or a
question about which data has no backup cannot be answered from the graph. Rejected: an External
System for the provider's backup storage, because nothing outside the estate is referenced, it has
no address and no name a reader could agree on, and it would read as a copy held outside the
account when such copies are commonly lost with it; and a value that copies the provider's backup
setting verbatim, which is spelled differently by every provider.

**Where a copy is held is on the Copy, not a `region` of the Copy.** A property's domain holds
details or entities, never both, and `region` says where a resource is, which is not where copies
the provider keeps for it are. `copyRegion` is compared with `region` by the same rule, so the
question of whether a copy crosses a region is one comparison.

**Restore tests are a relation, not a repository property.** A flag on a repository that it holds
restore tests says where to search, and a last mile that is a search fails; it also cannot say
which copy is tested. What runs a restore is already a Pipeline, a Declared Resource, or a Deployed
Instance, and the restore job and the copy it restores are commonly declared in different
repositories, so the link between them is a connection no one file holds. It ends at the holder,
with the sources restored on its detail wherever the job names them. Rejected: ending it at the
source with the holder on the detail, which makes "how is this database restored" one hop shorter
but leaves the relation no longer saying what the job reads. Its runs are the CI
system's, as a deployment's are, so the estate holds the pipeline and job they are queried by and
never a result. Rejected: a restore as an entity or an event in the graph, which is the provider's
or the CI system's history.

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

### Repository organization and software relationships

An exclusive monolith, monorepo, service, or none classification mixes software architecture with
repository organization. Multiple projects can include monolithic software and independent
Services. Independent boolean properties express what a repository holds: software,
infrastructure as code, and CI/CD definitions, in any combination; `implements` supplies software
relationships without a second classification that can disagree with them. A structured property
named `contains` would also collide with infrastructure containment. The draft `repositoryRole`
property is replaced rather than retained as a competing classification, and one holding only
shared CI/CD definitions had no role to take. `hasCode` is a boolean beside the edges because
missing edges mean software not recorded, so only a confirmed value tells a Repository holding no
software from one whose software nobody recorded.

The draft `monorepo` boolean, whether a Repository holds multiple software projects or deployable
units, is removed. It answered nothing the `implements` edges and `hasCode` do not: how many
Applications and Services a Repository implements is read from the edges, and "software project"
had no definition a reader could check a value against.
