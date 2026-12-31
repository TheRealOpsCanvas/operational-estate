# Shared-class wire mapping

This mapping covers Application, Component, Environment, Deployed Instance, Repository, and Core
Infrastructure. It maps existing vocabulary into a JSON profile; it adds no classes or RDF terms.
Team retains its ontology support for alternate names without joining this six-class profile.

## Names and alternate names

`estate:name` represents the current descriptive name. For Core Infrastructure it maps to required
`properties.name`: a nonblank string when known, otherwise JSON `null`. In RDF, unknown means no
`estate:name` assertion. An omitted required JSON member, an empty string, and a literal string
`"null"` do not represent that unknown value.

For Application, Component, Environment, and Deployed Instance, each `estate:alternateName` value
maps to an entry in required, non-null `properties.aliases`. Entries are unique nonblank strings,
and `[]` is valid. On import each entry becomes an alternate-name value; order has no meaning. There
is no `estate:aliases` predicate. Former names retained on rename survive this mapping and import.

Names and alternate names do not replace established keys. Import preserves the canonical class
and key, even when an installation uses different local identifiers or serialization base URIs.

## Repository contents and compatibility

A Repository carries no property saying what it holds. Its Components, through `implementedIn`, and
its Pipelines, through `declaredIn`, say so, and that it was read and holds none is a scan's record.
The removed drafts `repositoryRole`, `hasCode`, `hasIaC`, and `hasPipelines` are not this mapping,
and exporting one as an `estate:` predicate is not conformant.

A consuming profile that holds these values must not convert a missing one into a confirmed
negative, and must not create Components from a `true` one, which names none. Its contract, shared
vectors, and adapters must agree on version negotiation, or explicit rejection, between profiles
that carry them and this mapping. Those coordinated downstream changes are separate from the
ontology amendment. The existing `estate:contains` remains the inverse of infrastructure `within`.
