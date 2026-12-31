# Operational Estate

**Operational Estate** is an open, vendor-neutral ontology of a software estate: what an
organization builds, where it is placed, what exists in the cloud to run it, who owns it, how it is
delivered, and how to reach it.

Every catalog, cost tool, observability tool, and CI system describes part of the same estate in
its own words, and none of them joins the others. "Prod" names an application's environment and the
cluster it runs in; "the service" names a unit of software and a running copy of it; "the platform"
names a team, a repository, and a tenant. Operational Estate gives each of those words exactly one
meaning, and gives the connections between them a form that people, tools, and AI models can all
read and check.

## Status

**Draft.** Every term is `draft` and may change until the first published version. The prose
specification and the OWL vocabulary are kept in step by a check. The constraints on networks,
copies, Environments, Components, and States are stated in SHACL; the rest of the constraints,
worked examples, and competency-question queries are on the [roadmap](docs/roadmap.md).

| Document | What it holds |
|---|---|
| [docs/spec/operational-estate.md](docs/spec/operational-estate.md) | The model: principles, classes, relations, keys, constraints |
| [docs/competency-questions.md](docs/competency-questions.md) | The questions the model must answer, and how each is answered |
| [ontology/estate.ttl](ontology/estate.ttl) | The vocabulary in OWL: every class and relation, with definitions and inverses |
| [ontology/estate-shapes.ttl](ontology/estate-shapes.ttl) | The constraints in SHACL, so far those on networks, copies, Environments, Components, and States |
| [docs/roadmap.md](docs/roadmap.md) | What comes next |

## Identifiers

| | |
|---|---|
| Name | Operational Estate |
| Prefix | `estate:` |
| Namespace | `https://w3id.org/operational-estate#` (reserved; not yet served) |

## Governance

Operational Estate was started by [OpsCanvas](https://opscanvas.com), which maintains a reference
implementation. The specification names no product and depends on none, and it is written so that
anyone can implement it. It is hosted here while it is young, and it will move to a neutral home as
it gains contributors. The namespace does not depend on where this repository lives.

## Checking

```
pip install -r tools/requirements.txt
python tools/check.py
```

The check parses the vocabulary, asserts its structural consistency, and confirms it names the same
classes, relations, and endpoints as the prose specification. It checks that the SHACL shapes name
only terms the vocabulary declares and allow the values it lists. It then parses the specification's
Turtle examples as RDF 1.2 and checks the rules every detail keeps, and checks that the walk of
every competency question uses only relations the vocabulary allows and joins up from where it
starts. It runs on every pull request.

## Contributing

Questions, disagreements, and new competency questions are the most useful contributions. See
[CONTRIBUTING.md](CONTRIBUTING.md).

## License

[Apache License 2.0](LICENSE), for the specification text and every file in this repository.
