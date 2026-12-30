# Roadmap

The prose specification comes first. What follows turns it into files a machine can check, and
tests it against estates other than the one it was first drawn from.

## Vocabulary and constraints

- Done: [`ontology/estate.ttl`](../ontology/estate.ttl), every class and relation in OWL under the
  `estate:` prefix, each with its definition, what it is not, its aliases, its key rule, and its
  maturity. Every relation between entities has an inverse, and a relation that carries data puts
  it on an RDF 1.2 reifier of a detail class. `tools/check.py` asserts its structural consistency
  and its agreement with the prose specification, and checks the specification's Turtle examples
  against the rules every detail keeps, as SPARQL 1.2 queries run with pyoxigraph.
- PROV-O used directly for provenance: `prov:wasDerivedFrom` for a citation, `prov:Activity` for a
  scan, `prov:wasAttributedTo` a `prov:Agent` for a confirmation, `prov:generatedAtTime` for the
  as-of.
- Started: [`ontology/estate-shapes.ttl`](../ontology/estate-shapes.ttl), with the constraints on
  networks, copies, Environments, Components, and States: which classes carry a network role,
  region, zone, or environment tier, at most one network role and one tier, from its listed values;
  a Deployed Resource carrying only the values its Declared Resource carries; a subnet within at
  most one network; a warning for an account zone with no Cloud Account; a warning for a restore
  from something that holds no recorded copy; what each kind of Component can have; a State or a
  Deployed Resource provisioned for at most one thing, and never both where one made the other; and
  exactly one deploy target per Deployed Instance. `check.py` checks that the shapes name only
  declared terms and the values the vocabulary lists.
- To come in `estate-shapes.ttl`: SHACL for the rest of what OWL cannot state. Key derivation;
  exactly one Scope per Deployed Instance; relation endpoint classes; the rules every detail keeps,
  moved from SPARQL once SHACL 1.2 is published and a validator reads RDF 1.2; no individual
  `prov:Person` and no relation touching one; no value on a `readsSecretsFrom`; at most one current
  `declaredAs` per Deployed Resource; at most one current `madeBy` per Deployed Resource,
  `recordedIn` per State, and `runsOn` per Deployed Instance; values only from a property's listed
  set; `ownedBy` targeting only a Team; a warning for a Restore that names a source with no recorded
  copy at its holder; validating examples against the shapes.

## Competency questions and worked estates

- A SPARQL query for each competency question, over the pointer set it names.
- A primary worked estate: an application with a Component built in its own repository and deployed
  from a separate deploy repository, public software deployed from a public chart with the resources
  its chart provisions, a production environment spanning two cloud accounts, one application on two
  clusters in one environment at different versions, a load balancer that Kubernetes manifests
  cause, a cluster provisioned for Core Infrastructure, a deploy role and its trust, a secret read,
  observability identifiers per instance, a shared library two Components require, a root applied
  for two targets, a database with backups the provider keeps, an export to a bucket in another
  account, a replica in a second region and a restore job for one backup, and a team that owns the
  Component.
- Four archetypes: a single serverless function in one account; a large Kubernetes estate with a
  platform team and a service shared across applications; serverless on managed services with no
  cluster; virtual machines deployed by scripts with no pipeline. Any fact that has to be forced in
  is recorded as a defect in the model.
- A deliberately wrong example the shapes must reject: an environment with two applications, a State
  provisioned for two things, a `prov:Person` individual, and a secret reference carrying a value.

## Tooling

- Extend `tools/check.py`, which already parses the vocabulary, checks its structural consistency,
  and checks it against the prose specification, to validate every example against the shapes,
  confirm the wrong one fails, and run every competency question over every example.
- A generated human rendering of the vocabulary, checked for staleness.

## Later

- The first published version, once RDF 1.2 is a W3C Recommendation.
- A JSON-LD context, so JSON that implementations already produce can be read as the vocabulary.
- Alignments to OpenTelemetry semantic conventions and FOCUS, the two standards an estate's
  telemetry and cost rows already use, with a note on each lossy mapping.
- Alignments to TOSCA, Backstage, or CSDM, when a conversation needs one.
- Serving the vocabulary at its namespace.
- A neutral home for the project.
