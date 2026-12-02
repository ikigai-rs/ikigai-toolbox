# Changelog

## 0.6.0

- Moved to ikigai-core 0.5.7, which enables clean reuse by default (ledger #4659).
  Bump the minor version because the public API exposes core types.
- Update ikigai-fn to 0.13.0, ikigai-conformance to 0.16.0, and ikigai-rdf and
  ikigai-fs to 0.7.0 so hosts and tests link one core.

## 0.5.1

- Tighten `TOOLBOX_CSP` to deny unlisted resource types and limit images to the
  data URI used by the favicon.

## 0.5.0

- `urn:toolbox:check:{iri}` refuses an `iri` or `shapes=` that is not an absolute IRI
  (`InvalidArgument`), as `urn:toolbox:input:{iri}` already did. A value with no scheme
  stayed a dot segment in the page's input path: `..` composed `/toolbox/input/..`, which
  the browser resolves to `/toolbox/`, so the page fetched the base as its input.
- Move to ikigai-core 0.4.0 (scope opacity, structured denials; the cascade, ledger
  #3893). Bump the minor version because the public API exposes core types.
- Update ikigai-fn to 0.12.0 and the dev dependencies ikigai-conformance to 0.15.0,
  ikigai-rdf to 0.6.0, and ikigai-fs to 0.6.0, each on core 0.4.0, so test hosts
  link one core. The test host's denial is built with `Error::Denied(...into())`.

## 0.4.0

- Move to ikigai-core 0.3.0 for deliverer-scoped held content (ledger #2965).
  Bump the minor version because the public API exposes core types.
- Update ikigai-fn to 0.10.0 and the dev dependencies ikigai-conformance to
  0.14.0, ikigai-rdf to 0.5.0, and ikigai-fs to 0.4.0 so test hosts link one core.

## 0.3.0

- Move to ikigai-fn 0.9.0 and ikigai-core's floor 0.2.8, so a host on ikigai-fn 0.9
  links one copy of it. A minor bump because the dependency's API moved; this
  crate's names and pages are unchanged, and the view snapshots did not move.
- ikigai-fn 0.8 issues an unquoted `<iri>` marker argument as a reference. The page
  template writes none, and an argument of a request that fills a marker stays a
  value. `tests/references.rs` holds both, what such a marker would do, and that
  `urn:toolbox:check:{iri}` reads nothing itself: its input reads as the caller.

## 0.2.1

- `urn:toolbox:{name}` passes its file's body through (ledger #2290). The kernel's
  body path (`invoke_body`) hands on the base's answer as it came, relabeled with
  the media type the name fixes, and no longer re-wraps collected bytes. An fs
  `Replay` keeps its validator, its length and its range reads, and a file larger
  than the run's byte budget streams without being held whole. The bytes path
  (`invoke`) keeps its behavior and its bounds: the same answer, collected, and
  `OverBudget` past the budget. `tests/bodies.rs` covers both paths.

## 0.2.0

- Move to ikigai-core 0.2.0, the streams release (ledger #2261). This is a
  breaking dependency update because core types appear in the public API.
- Update ikigai-fn to 0.7.0, ikigai-fs to 0.2.0, and ikigai-rdf to 0.3.0 so
  hosts link a single core 0.2.0.
- Run ikigai-conformance 0.11.0 with DATATYPES and FAILURES enabled by default.
  Waive DATATYPES for the file endpoint because its media type follows the
  filename rather than content negotiation; the manifest's Turtle face remains
  covered by the file tests.
