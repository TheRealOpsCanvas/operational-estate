# Rename continuity conformance scenarios

These scenarios exercise the [identity contract](../spec/operational-estate.md#6-identity-and-keys)
for eight classes. They specify fixtures, operations, and semantic invariants for any
implementation. A valid snapshot alone cannot prove continuity: both an original and an incorrectly
rekeyed graph can satisfy structural constraints.

## Fixture and comparison

Load two Repositories, `shop-code` and `platform-code`, with distinct canonical remotes. Load
Application `shop`; Component `user-svc`, of kind `code` at path `services/user-svc`, implemented in
`shop-code`; Environment `prod` placed under `shop`; and Instance `user-svc-prod` in `prod`,
instantiated from `user-svc`. Load Core Infrastructure declared in `platform-code` with the target
name `shared`, initially with no descriptive name. Add a Component `gateway`, of kind `helm`,
implemented in `platform-code` and an Instance `gateway-shared` in that Core Infrastructure,
instantiated from `gateway`. Load a Cloud Account with no name, and an Identity `within` it with no
name, each with a distinct provider identifier; `user-svc-prod` `runsAs` the Identity. Record every
established class/key pair and every relationship endpoint before editing.

These labels describe fixture entities, not a prescribed key encoding. Include the forward edges
`declaredIn`, `implementedIn`, `placedUnder`, `deployedInto`, `instantiatedFrom`, `within`, and
`runsAs` just specified. Implementations may materialize inverses; comparison treats those as the
same relations. Use a fresh baseline for each case, then repeat with successive renames to check
accumulated aliases.

Compare established identities, descriptive values, and relationship endpoints. Ignore ordering,
installation-local IDs and base URI prefixes. Do not ignore changes to keys embedded in dependent
keys. Full-record digests may change when descriptive content changes.

## Common sequence

For each case below:

1. Export the loaded fixture and retain the identity and relationship baseline.
2. Apply only the specified descriptive edit. Export again. The edited entity keeps its key, has
   the new name, and retains the former name as an alternate name where that class supports it.
   All existing alternate names remain. No duplicate entity appears.
3. Compare all dependent keys and relationship endpoints with the baseline. They remain unchanged,
   including any relation details whose identity incorporates those endpoints.
4. Import into a second instance with different local identifiers and export. Canonical identities,
   names, alternate names, and references equal the first export. Historical attribution is
   preserved when available, never fabricated to account for an old name.
5. Rename the same established entity again in the second instance and import the export back into
   the first. Check the same invariants and the accumulated former names in both directions.

## Class cases

- **Application:** rename `shop` to `store`. Preserve Environment placements
  and the established keys of the Environment and its Instance.
- **Component:** rename `user-svc` to `account-svc`. Preserve its key, which holds no name, its
  implementation, and the Instance's reference to it.
- **Environment:** rename `prod` to `live`. Preserve placement under the Application and the scope
  key embedded in `user-svc-prod`'s established key.
- **Deployed Instance:** rename `user-svc-prod` to `account-live`. Preserve Scope, what it runs on,
  and Component references. Repeat independently for `gateway-shared` in the Core Infrastructure
  scope.
- **Core Infrastructure:** add the name `foundation` to the unnamed entity, then rename it to
  `shared-platform`. Preserve its Repository and target name, and scoped Instance keys. No alternate
  name is required for this class. The wire profile maps the initial unknown name to `null` and
  later names to strings.
- **Repository:** rename the descriptive label `shop-code` to `store-code`. Preserve canonical
  remote identity and all dependent keys and references. Repeat with access spellings or transports
  that the implementation resolves to that same canonical remote. No alternate name is required.
- **Identity:** add the name `user-svc-runtime` to the unnamed entity, then rename it to
  `accounts-runtime`. Preserve its provider and provider identifier, `within`, and the Instance's
  `runsAs`. No alternate name is kept.
- **Cloud Account:** add the name `shop-production` to the unnamed entity, then rename it to
  `store-production`. Preserve its provider and provider identifier and the Identity's `within`. No
  alternate name is kept.

## Collisions, and what is another entity

Add a second Component with the same descriptive name in a different Repository, and a second
Environment with the same name under a different Application. Both identities remain distinct
through export/import. Reusing names in these different scopes is permitted.

For a conflicting name or alternate name in the same identity scope, record the implementation's
explicit collision policy and exercise it. It may refuse the edit or preserve distinct established
identities and report ambiguity; it must not silently merge or rekey either entity. The ontology
does not prescribe global descriptive-name uniqueness or automatic matching by an alias.

Add a second Identity with the same name `within` a different Cloud Account. Both remain distinct
through export/import, because the name is in neither key.

Add each of these in turn, and check that it is another entity and that the first keeps its key and
its relations:

- `user-svc` deployed to a second cluster in `prod`: a second Instance in the same Environment. Then
  remove the first: it is invalidated, and the second does not change.
- `user-svc` deployed into another Environment.
- `user-svc` on one cluster, read from a job that writes the cluster's context name and from a
  manifest that writes its address: one Instance once both are known to be that cluster, with the
  facts of both. Two clusters whose controllers write the same address: two Instances.
- A Team under another name that no source or practitioner says is the first: another Team.
- A Core Infrastructure of the same Repository for another target name.
- An Identity, and separately a Cloud Account, with another provider identifier.
- A State whose record is at another address.
- A Component at another path. Put the code of `services/user-svc` in `apps/user-svc` instead and
  read again: a Component keyed by the new path appears, the old one is invalidated, and
  `user-svc-prod` keeps its key and is instantiated from the new one. Then put other code at
  `services/user-svc` and read again: it has the key that path always has. A second reader that
  reads only the final state derives the same keys. Repeat with a Declared Resource in that
  Component.

Then rename or transfer a Repository at its git host, so that its old remote redirects to the new
one. It is the same Repository with the new remote: the keys of its Components, Pipelines, and Core
Infrastructures hold the new remote, and their relations and confirmed facts are kept. Repeat with
no redirect and no confirmation: the two remotes are two Repositories, and nothing is joined by
name.

An implementation that cannot do one of these refuses explicitly and leaves the original graph
intact. These scenarios do not require deduplication of independent discoveries.

## Evidence and tooling

A report records implementation revision, fixture, operation, observed exports, expected invariants,
and result for each case. Use pass only for an exercised invariant, fail for a demonstrated
violation, and unverified for missing evidence. Static inspection of a test is evidence of its
intended coverage, not a successful execution. Report partial coverage at the invariant level.
File focused implementation issues for demonstrated failures; extra implementation tests are
separate work.

An executable conformance runner is separate tooling work. It would need adapters for loading
fixtures, applying edits, exporting graphs, and comparing semantic identities. Neither such a
runner nor a full synchronization suite is required to publish this ontology amendment.
