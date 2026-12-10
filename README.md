# Agentic System Core — Python

Two checkers and a small reading API for AgenticSystemCore knowledge nodes, in
pure Python, plus one `agsc` command that runs those and hands every other verb
to the Node engine.

**This is not a second implementation of the engine.** Building a Bundle,
emitting a site, composing, importing, exporting and governing all stay with the
Node package `agentic-system-core`. What this package gives you is the part a
consumer needs when there is no Node on the machine: checking a published node's
discovery file, checking and running a conformance-vector set, and reading a
node's links, digests, chunks and graph. A full Python implementation of the
engine may come later; when it does, this text will change.

Standard library only. No runtime dependency, and none is planned: everything
here is either a rule of the specification or something Python already ships.

**What the specification is, and what is different about it.** AgenticSystemCore turns
a folder of Markdown files into a knowledge node that people and agents can find,
verify and cite. Other systems have some of these properties; to the author's knowledge none has
them together: a knowledge base a machine can find through registered web mechanisms,
an integrity digest on every artefact link of its discovery document, a typed graph with a published vocabulary, bytes
pinned by conformance vectors, a person on every merge — directly, or by a standing
rule that person recorded — and a starting harness of seven kinds of file out of the same files, with no
server. This package is the Python reader and checker of such nodes; maintainers read
[docs/MAINTAINING.md](https://github.com/andreibesleaga/agentic-system-core-python/blob/main/docs/MAINTAINING.md).

## Install

```
pip install agentic-system-core
```

This installs the latest release. A release candidate of a later version is
installed only when asked for, with `--pre` or by naming its version.

Python 3.9 or newer; every release is tested on 3.9, 3.13 and 3.14. Python 3.9
reached its end of life in October 2025 and is still supported by this release.
To forward the other verbs you also need Node 22.13 or newer and the
npm package:

```
npm install -g agentic-system-core
```

**Two commands named `agsc`.** The npm package installs an `agsc` too, and it is
the engine's command line: its verbs are exactly the sixteen of the specification
(AGSC-09-07), so `validate-wellknown`, `validate-vectors` and `run-vectors` are not
among them, and it refuses them with `AGSC-E001`. The `agsc` here is a checker
distribution that runs those three itself and hands every other verb to the
engine. Two of the three, `validate-wellknown` and `validate-vectors`, are AGSC-09-90
contracts; `run-vectors` is an addition of this package. With both installed, whichever directory comes
first on your `PATH` decides which `agsc` you get; `python -m agentic_system_core.cli`
always reaches this one.

## What runs here

The checkers and the vector runner below run here. One part of the specification does
not: the domain layer (site vocabulary, domain keys, warrants, contexts, crosswalks and
SHACL shapes). In 1.1 only the engine checks it; its cases are reported not run with
that reason, and Python parity for it is one of the
["Ideas after 1.1"](https://github.com/andreibesleaga/agentic-system-core/blob/main/docs/ROADMAP.md#ideas-after-11)
of the engine's roadmap.

### `agsc validate-wellknown <file>`

Checks one discovery document — the file a node serves at
`/.well-known/knowledge-linkset` — against the rules that govern it: the media
type and profile, the link-set shape, the anchor, the member and target
ordering, the relation names, the target attributes, the digest form, the
surface declarations, and, with `--peer`, the mutual check between two nodes.

```
agsc validate-wellknown www/.well-known/knowledge-linkset --level 2 --json
agsc validate-wellknown www/.well-known/knowledge-linkset \
     --peer ../other/www/.well-known/knowledge-linkset
```

No node to check yet? The engine builds one. With the npm package installed, in a git
repository of Markdown items with at least one commit (the ledger a Level-2 node links
is derived from that history; without it Level 2 reports AGSC-E202 for the missing
ledger link, in both checkers):

```
agsc build --level 2
agsc validate-wellknown www/.well-known/knowledge-linkset --level 2
```

Levels 0 to 3 mean what the specification says they mean. At Level 0 and 1 the
shape, the names, the ordering and the digest form are checked. At Level 2 and
above the document must also be canonical bytes, every artefact link must carry
a digest, the graph link must carry its five bundle facts, and the ledger must be
linked with its head. A node that declares itself `restricted` must instead omit
its content facts, its ledger link and the digest of every target it does not
serve openly, and must carry exactly one `rel#access` link naming where a reader
obtains credentials (AGSC-11-20). A document that declares a newer MINOR of the
same MAJOR may use relations and attributes this version does not define: they are
ignored with the warning `AGSC-E506`, never reported as errors; a document of
another MAJOR gets no such tolerance (AGSC-00-21, AGSC-09-93).

From 1.1, at Level 2 and above, the chunks surface link of a document that declares
1.1.0 or later must carry `digest`, `agsc-chunk-count` and `agsc-chunk-set`
(`AGSC-E202` for each one missing), and the count and the set commitment are
recomputed over the chunk lines read, a sharded file's shards included (`AGSC-E201`
when they differ); an `agsc-ledger-length` is compared with the entries of the ledger
read (AGSC-06-44, AGSC-09-93). At every Level, an `a2a-card` declared on the node's own
origin must be a card the node serves, else the warning `AGSC-E210` (AGSC-11-16).

When the document is a file inside a `.well-known/` directory, every
same-origin target is resolved on disk and its digest is verified against the
real bytes — so a build output is checked completely with no network at all.

Output is the same diagnostics envelope the engine emits (`--json`), and the
exit code is the same: 0 pass, 1 fail, 2 usage fault.

**Reading a URL needs `--allow-network`.** This is the one deliberate difference
from the Node tool, which reads a URL argument without asking. Nothing in this
package opens a connection unless that flag is on the command line. With it, the
same protections apply: https only (plain http to loopback under `--dev`), every
resolved address classified and refused if it is private, link-local, loopback
or reserved, the connection pinned to the address that was classified, at most
three redirects, one ten-second deadline for each response from the request to
the last byte, and a cap of one mebibyte on the discovery document and of
32 MiB on any other file read; a fetch stopped at the deadline or a cap is
`AGSC-E907` (AGSC-11-10). Given a URL, the checker also reads the response
headers of the document and of every same-origin public file it fetches and
checks the rules on cross-origin reading and caching (AGSC-11-03, AGSC-11-05):
a missing header is `AGSC-E202`, a forbidden one `AGSC-E201`, errors at Level 2
and above and warnings below (AGSC-09-93); only a versioned copy under
`/ns/<x.y.z>/` may be `immutable` (AGSC-06-06). It reads the `Link` header of the
node's home page `/` too, which should carry the `describedby` link to the discovery
document: its absence is the warning `AGSC-E202` (AGSC-06-25, AGSC-06-40). Every
request of a run, redirects included, counts against one budget, 500 by default and
`--max-requests <1..2000>` to set it; the request past it is `AGSC-E906`
(AGSC-11-10(c)).

From Python, `agentic_system_core.wellknown.validate(target, level=2,
allow_network=True, fetcher=my_fetch)` reads a URL through a fetcher you supply
instead of the built-in one (`max_requests=n` sets the budget, which each call
spends once). It is called as `my_fetch(url, dev, cap=n)`, where
`cap` is the byte cap of that read — `1048576` for the discovery document,
`33554432` for any other file — and it returns `(final_url, headers, body)`:
the URL after redirects, the response headers as a dict with lower-case names,
and the body as bytes. A fetcher that refuses a read raises
`agentic_system_core.net.TransportError(code, message)`, for example
`AGSC-E907` when a response passes `cap`; the protections listed above are those
of the built-in fetcher, `agentic_system_core.net.fetch`, and a fetcher of your
own is responsible for its own.

### `agsc validate-vectors <dir>` and `agsc run-vectors <dir>`

`validate-vectors` checks a conformance-vector set against the file-format
rules: the required members, the closed area and level lists, the identifier
grammars, the file encoding, the canonical member order, and the resolution of
every rule identifier and every error code against the specification. An empty
set is a failure, not a clean run.

It also checks the `superseded_by` link: only a withdrawn vector carries it, and it
names a vector of the same set. A folder where not one JSON file sits at a vector's
path, `<area>/<prefix>-<nnnn>[-words].json` (one area folder, or a site's
`/skills/index.json`), is not a vector set: the verb reports AGSC-E901 and judges
none of its files. A missing folder is the same AGSC-E901 failure, exit 1.

Both verbs need a vector directory: this package ships no vector set of its own.
The vectors are in the npm package `agentic-system-core`, in its `tests/vectors/`
folder (after `npm install -g agentic-system-core`, `npm root -g` prints the folder
that holds the package), and in the same folder of the engine repository,
<https://github.com/andreibesleaga/agentic-system-core>. For example, from a clone of
the engine: `agsc run-vectors tests/vectors`.

Resolving identifiers needs the specification. This package ships a small index
of it — the rule identifiers, the registered error codes and the declared
version — derived from `spec/` by command; `--spec <dir>` derives the same index
from a live `spec/` directory instead.

Without `--json`, `validate-vectors --quiet` prints no human-readable output, and
`--root <dir>` names the folder that the file names in its findings are relative to.
`run-vectors --level 0|1|2|3` runs only the areas and cases that Level requires.

`run-vectors` executes the vectors. **It runs seven areas natively — `build`,
`discovery`, `frontmatter`, `graph`, `jcs`, `links` and `slug` — and names every
other area as not run, with the reason.** Each of the seven is derived from the
rule text of the specification alone, in the standard library:

| Area | What this package implements for it |
|---|---|
| `frontmatter` | a reader for the closed YAML subset of AGSC-02-02 (failsafe scalars, each rejected construct under its own code, line numbers), the item checks of spec/02, and the drop-in adoption of AGSC-02-90…93 |
| `slug` | the slug grammar and uniqueness |
| `jcs` | RFC 8785 canonical JSON with NFC before sorting |
| `links` | the fourteen Link keys and their inverses (the relation table of AGSC-03-01, shipped as data derived from the engine), the cycle and cluster-tree checks, the four warnings about what a Link says (a self-link, two relations a pair cannot both hold, a target of an unexpected kind, superseding a stable item: AGSC-03-23 to AGSC-03-26), heading anchors, and inline-link resolution over a small CommonMark 0.31.2 scanner (headings and inline links only, outside code; its subset is written down in `agentic_system_core/markdown.py`) |
| `graph` | the RDF dataset of spec/05, canonical `graph.nq` (every line a quad named by the Bundle IRI, AGSC-04-15), the byte-pinned `graph.ttl` profile of AGSC-05-10, `graph.jsonld` and the per-item `/pages/<slug>.jsonld` files of AGSC-05-09, written with the published context, the JSON-LD context of AGSC-06-32 with the compaction it round-trips, the readings of the Link graph with their reasons (AGSC-05-33), the ten questions of AGSC-05-34, the SKOS view of AGSC-05-36, and the context address that stays `1.0.0` whatever the ontology version (AGSC-05-09, graph-0043) |
| `build` | the `search.json` tokenizer and index, static query fragments, the served header set, `security.txt` (with a declared disclosure page), the content version, the `/now/` line (a restricted node's too) and the staleness comparison |
| `discovery` | `/llms.txt` and `/llms-full.txt` byte for byte (the 1.1 layout, a restricted node's header too), reachability, the sitemap and robots facts, the link-set writer, the discovery-document checks including the restricted-node rule of AGSC-11-20 and the chunk facts of AGSC-06-44, and the web connection of a node as data and bytes: the Signposting links of `/` (AGSC-06-40), the home page's Dataset block (AGSC-06-41), the opt-in `ard.json` and `ai-catalog.json` (AGSC-06-42) and the A2A agent card (AGSC-06-34) |

Vectors of these seven areas that `run-vectors` reports as not run, each with its reason:

- Seventeen need a whole Bundle build: `build-0015`, `build-0017`, `build-0020` to `build-0023`, `build-0025` to `build-0030`, `build-0033`, `build-0034`, `disc-0018`, `disc-0032`, `graph-0027`.
- Six need a writer this package does not carry, the HTML item pages, the chunk files, the closure file of `export --closure` (with the OWL 2 RL rules of AGSC-05-37) or the whole link table of AGSC-06-08 (this package's link-set writer covers part of it): `build-0031`, `build-0032`, `build-0037`, `disc-0020`, `disc-0021`, `graph-0041`.
- Eleven belong to the domain layer (site vocabulary, domain keys, warrants, contexts, crosswalks, SHACL), which only the engine checks in 1.1: `fm-0022` to `fm-0025`, `fm-0027`, `graph-0042`, `graph-0044` to `graph-0046`, `links-0018`, `links-0019`.

Eight of the whole-build cases are still checked by this package: the test suite has
the engine build each Bundle, and `agentic_system_core/areas/build_tree.py` checks every
expectation of the 1.0 surface cases (`build-0020` to `build-0028`, less the withdrawn
`build-0024`) against the files written.

The other areas need a Bundle build, the engine's composition or governance
modules, or its command-line surface. Nothing is ever counted as a pass that
was not executed, and nothing is silently skipped.

The pending list is the engine's: a file `{"pending": [ids], "reason": {…}}`,
found beside the vectors or named with `--pending`.

### `agentic_system_core.reader`

```python
from agentic_system_core.reader import DiscoveryDocument, read_chunks, read_graph

node = DiscoveryDocument.from_path("www/.well-known/knowledge-linkset")
node.anchor                      # 'https://example.org/'
node.links("graph")              # the rel#graph targets
node.peers()                     # the nodes it federates with
node.surfaces()["chunks"].href   # where the chunk export is

link = node.links("alternate")[0]
link.verify(open("www/llms.txt", "rb").read())   # digest against bytes you hold
link.fetch(my_fetcher)                            # nothing fetches by itself
```

`read_chunks` reads `chunks.jsonl` into a list of records, or returns the shard
manifest as it stands when the file is one. `read_graph` reads `graph.jsonld` as
plain JSON — no RDF library, no triples; turning it into a graph is a job for a
library you choose. Both take the bytes or text you already hold; `read_chunks_path`
and `read_graph_path` take a file path instead. `link.fetch(fetcher)` calls your
callable with the link's `href` alone, not with the three arguments of the fetcher
that `validate` takes.

A member the reader does not know — in a chunk line, a chunk manifest, the graph or
a discovery document of a later version of the specification — is neither refused
nor rewritten: it is kept as it stands, and the calls above simply do not read it
(AGSC-00-21).

A digest is an RFC 9530 dictionary member, whose value RFC 9530 defines as "a
Byte Sequence (Section 3.3.5 of [STRUCTURED-FIELDS]) that conveys an encoded
version of the byte output produced by the digest calculation" — base64 between
two colons, which is why it reads `sha-256=:<base64>:`.

## What forwards to Node

Every other verb: `init`, `lint`, `build`, `verify`, `ci`, `export`, `import`,
`compose`, `propose`, `review`, `refresh`, `skills`, `mcp`, `run`, `trace`,
`conform`. If the npm package's `agsc` is on the PATH, the call is handed to it
exactly as typed and its exit code comes back. If it is not, the command stops
with one sentence saying what to install. The call is made with a list of
arguments and never through a shell.

## Version

Two numbers, stated apart. The package version is `1.1.0`; the specification version
it implements is `1.1.0` (`SPEC_VERSION`). A patch of the package — a defect in a check,
a message — does not move the specification, and `agsc --version` prints both:
`agsc 1.1.0 (Python package; specification 1.1.0)`. Python packages use PEP 440, which
spells a release the same way as SemVer, so the version on PyPI is `1.1.0` too; a
release candidate is spelled differently: SemVer's `X.Y.Z-rc.N` is PEP 440's
`X.Y.ZrcN`. A release is tested against the engine at its package tag of the same
version (`v1.1.0`).
What changed in each version, and what the checker may now report, is in the
[change log](https://github.com/andreibesleaga/agentic-system-core-python/blob/main/CHANGELOG.md).

## The vector copies in this repository

`tests/fixtures/vectors/` holds byte-identical copies of the vectors of the
seven areas this package runs, so that the test suite proves the promise
without needing the engine checkout. When the engine is beside this
repository, one test compares the copies with the originals byte for byte and
fails if they have drifted, and another runs the engine's own vector runner
over the engine's live set and requires the two runners to agree on every
vector of those seven areas.

## Equivalence with the engine's checker

The discovery-file checker is meant to give the same verdict as the engine's
`tools/validate-wellknown` on the same input. The test suite proves it: both
tools are run over the same documents — the fixture set, a document taken from
the engine's own conformance vectors, the built discovery files of two live
sites, two nodes the engine builds for the run (its minimal fixture and the
demonstration node) and a set of deliberately broken files — at every Level, with
and without a peer, and the status, the counts and the position and code of every finding
are compared. Message text is not compared: the specification leaves a message
unspecified so it can be translated, and pins the code. That test is skipped,
with a message saying so, when Node or the engine checkout is not present.

One difference is known. When a digest target (`llms.txt`, say) or the ledger
is a directory instead of a file, the engine's checker reports `EISDIR`, Node's own
error name and not a registered code, and this package reports AGSC-E901, a
target not found on disk. The exit code, the status and the counts are the same.
A test pins the difference, so it fails once the engine reports a registered code.

A second difference is in the agent card. A responder's `security_schemes` and
`security_requirements` (AGSC-06-34) pass, in the engine, through the official A2A SDK's
codec, which writes only the members A2A defines; this package has no SDK and leaves out
only empty strings and empty lists, as the codec does, so a member A2A does not define is
carried here and dropped there. The cases (`disc-0038`) state A2A's own members only.

## Tests

```
python -m venv .venv && .venv/bin/pip install -e ".[test]"
.venv/bin/python -m pytest
.venv/bin/python -m coverage run -m pytest && .venv/bin/python -m coverage report
```

Deterministic, fixed data, no clock, no network. The subprocesses are the Node tool
and vector runner in the two equivalence tests, and the workflow steps that
`tests/test_ci_workflows.py` runs on scratch input. The tests that need Node and the
engine checkout beside this repository (`../agentic-system-core`, or the checkout the
environment variable `AGSC_ENGINE_DIR` names) are skipped, with a message, when either
is absent: a fresh clone passes with those skipped, and a pull
request is checked with the engine present
([docs/MAINTAINING.md](https://github.com/andreibesleaga/agentic-system-core-python/blob/main/docs/MAINTAINING.md)).

## Citation

This package is archived on Zenodo. All versions:
[10.5281/zenodo.25038798](https://doi.org/10.5281/zenodo.25038798); version 1.1.0:
[10.5281/zenodo.25038799](https://doi.org/10.5281/zenodo.25038799). To cite the AgenticSystemCore
format itself, use the citation the engine repository gives in its `CITATION.cff`.

## Licence

Apache-2.0. See `LICENSE`.

The conformance vectors copied under `tests/fixtures/vectors/` and the rule index in
`src/agentic_system_core/data/` come from the specification's distribution and keep the
licences stated there (the engine repository's README and `LICENSE-CONTENT`).

## How this is made

This work is written and maintained by Andrei N. Besleaga with the help of AI
assistants. A person decides what is written, an assistant drafts and checks it, and a
person reads, edits and approves everything that is published and answers for it. Every
published item records how its text was made and names the person accountable for it.
Written with AI assistance, reviewed and published by a person.
The assistance covered text and code alike. This package calls no AI model. What an
assistant or agent writes from this work is its own output, not a statement by the author.

## What this does not claim

This is the independent work of one person, published as it is, with no warranty of any
kind and no liability for anything that follows from using it. Nothing in it is legal or
professional advice. No standards body, foundation, company or institution named in this
repository has reviewed, approved or is connected with this work, and it is not a document
of the IETF, of the W3C or of any other body. Other product and organisation names are the
marks of their owners and are used only to say what is being talked about.
Every right not expressly granted by the licences is reserved, and nothing here promises
that the work or its addresses will stay available.

## Notice

AgenticSystemCore™ is a trademark of Andrei N. Besleaga. Other names belong to their owners.

© 2026 Andrei N. Besleaga. Code: Apache-2.0. Schemas, ontology, identifiers and the
discovery document: CC0-1.0.
