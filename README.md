# trureturing-mdbook

This repository projects the `Blueprint/`, `Problems/` and `Library/` Markdown content of
[the-omega-institute/trureturing](https://github.com/the-omega-institute/trureturing) into an
mdBook site and publishes it through GitHub Pages. The site is a derived artifact for browsing
and search — it is not the source of mathematical truth. That is always the upstream repository
and its Git history.

Trureturing includes Levent Alpöge’s proofs of the classical Riemann hypothesis and Dirichlet GRH through `import D5.S3.Zeros.GRH`. [D5 entry](https://github.com/the-omega-institute/trureturing/blob/a19094368d5f93838c5f275a589d5846b7818580/D5/S3/Zeros/GRH.lean) · [Frozen declarations](https://github.com/the-omega-institute/trureturing/blob/a19094368d5f93838c5f275a589d5846b7818580/Golden/Frozen/state/D5/S3/Zeros/GRH.lean.json)

A workflow checks the upstream `dev` branch on a nominal 15-minute schedule
(`7,22,37,52 * * * *` UTC). GitHub may delay or skip scheduled runs, and build and deployment
time adds to publication latency. A lightweight probe captures one commit SHA and compares it
with the public deployment's `provenance.json` before installing tools or fetching history.
Only an identical upstream SHA **and** generator revision skip the build. Missing, malformed or
unreachable provenance attempts a build; failed builds or deployments leave the previous public
provenance in place, so later checks retry. Main pushes and manual runs always rebuild.
A scheduled check that finds another run of the workflow unfinished builds nothing and leaves
the update to that run. A run unfinished for more than three hours is stuck rather than
building and is passed over: GitHub once left a run queued with no jobs, beyond cancelling or
deleting, and it held back every scheduled build for 11 days.

The build fetches exactly that captured commit with full history, publishes only the
regular `Blueprint/**/*.md`, `Problems/*.md` and `Library/**/*.md` blobs from that tree,
and derives the navigation (a folded menu without section numbers, where a directory
whose only content is one subdirectory shares the entry of that subdirectory, so
`Blueprint / D5` is one entry), the home page, an
external open problems page, a first-parent changelog covering the last 7 dates with changes,
and a provenance record. It then
builds with pinned mdBook (built from source with one patch, see below), KaTeX under Node and
Pagefind Extended, links every page back to its
upstream source on GitHub, and deploys only after the source
set, page mapping, math output, relative links and artifact size all pass their gates.
mdBook's single-page print view is disabled: it repeats every chapter in one file of about
350 MB that no browser opens, and with it the artifact exceeded GitHub Pages' 1 GB limit.
For the same limit, formulas ship as TeX and are rendered in the reader's browser:
pre-rendered KaTeX HTML averaged 2.9 KB per formula and had grown to more than half of a
1,026 MB artifact.

A defect in one upstream page does not keep the site from publishing. What can be repaired is:
a formula using a common package macro, Markdown-escaped backslashes or a macro defined only
in the quoted paper still renders (the last with that macro's name in red); prose such as
`[1 ⊗ RED_κ](ρ)` stays text; a link to a Blueprint page missing from the snapshot points at
its Lean module; a problem whose reading note is not written yet cites its dossier's DOI or
URL; and a dossier locator that differs from its note's (another arXiv version or anchor) is
no defect, as the entry cites the note. What cannot is shown in a degraded form, and the build
log carries a GitHub warning naming the upstream file to fix: a formula KaTeX still cannot
render is shown as its TeX source; a formula that Markdown places inside code (an indented
block, or a code span a stray backtick opens) is shown as markup; an anchor whose relative
target is malformed, leaves the site or does not exist keeps its text but loses its link;
unpaired `$$` delimiters stay as text; and a dossier, reading note or resolution record the problem page cannot interpret is
left out of that page (the files themselves are still published). Failures that do not belong
to one upstream file — Git reads, the projected source
set, page mappings, provenance, tool versions, missing non-anchor resources and the artifact
size — still stop the build.

The generator also owns `information-escape.md`, an English static worked route titled
“What can these observations distinguish?”. Its four-state table and fixed-catalog comparison
are educational enumeration, not a new theorem or a certified judge run. The chapter, home
route and nearby sidebar entry appear together only when the captured Git tree contains regular
files at all three exact paths `D5/S3/ConceptDynamics/InformationEscape/{EscapePairs,StructuralNovelty,TheoremUnit}.lean`.
Otherwise the home page links to the clearly labelled current upstream methodology. Git read
failures stop the build. Formal source links use the captured SHA; a local EscapePairs Blueprint
link appears only when its exact page is published. This availability check verifies destinations,
not semantic compatibility with arbitrary future source revisions. The walkthrough was checked
against upstream `45762b6eeecc99923d7e1238136072019a8ab1a4`; operational guidance and the Normative Draft
are explicitly linked to current `dev`. Derived prose does not enter the upstream `file_count` or
change any projected source bytes. The complete route works without JavaScript.

Nothing derived is committed. The upstream checkout, the projected source tree, `SUMMARY.md`, the
changelog, the search index and the built book are all recomputed on every run and never enter the
Git index.

Provenance includes `upstream_sha`, `file_count`, `tool_version`, `built_at` and
`generator_revision`. The generator revision is a SHA-256 digest of the named build inputs in
`scripts/site_freshness.py` (configuration, workflow and build scripts), so even local edits are
identified accurately. One UTC build timestamp is shared by provenance, the home page and the
problem page. It describes when that snapshot build began; it is not a last-checked timestamp.
Checks that skip an identical deployment leave the snapshot timestamp intact.

For recovery or branch validation, dispatch **Build and deploy Pages** on the desired ref.
A branch run builds, verifies and uploads the Pages artifact for inspection. Only a successful
build with an uploaded artifact on `refs/heads/main` can deploy. Each ref has its own concurrency
group; production runs are serialized. No upstream dispatcher or additional secret is required.

## Local build

Requires Python with the standard-library features used by the scripts, Git, Node with npm,
the patched mdBook described below and Pagefind Extended. Use [.github/workflows/pages.yml](.github/workflows/pages.yml)
for the tested build environment and executable pins,
[package.json](package.json) and [package-lock.json](package-lock.json) for the Node dependency,
and [book.toml](book.toml) for the mdBook configuration and preprocessor commands:

```sh
npm ci --ignore-scripts --no-audit --no-fund
SITE_SRC="$(mktemp -d)"
python3 scripts/build-site.py /path/to/trureturing "$SITE_SRC"
MDBOOK_BOOK__SRC="$SITE_SRC" mdbook build --dest-dir book
python3 scripts/render_source_links.py /path/to/trureturing "$SITE_SRC" book
python3 scripts/render_page_sources.py /path/to/trureturing "$SITE_SRC" book
python3 scripts/compact_pages.py book
python3 scripts/search_titles.py "$SITE_SRC" book
pagefind_extended --site book --force-language zh
python3 scripts/verify-site.py /path/to/trureturing "$SITE_SRC" book
```

mdBook is v0.5.4 built from its tagged commit with
[patches/mdbook-0.5.4-linear-page-render.patch](patches/mdbook-0.5.4-linear-page-render.patch).
Stock mdBook puts the whole chapter list, which only `toc.js` and `toc.html` read, into the
template data of every page and copies it a few times per page, so rendering grows with the
square of the chapter count: at 34,000 chapters it took over 40 of the build job's 45 minutes,
and most builds timed out. The patch drops the list once those two files are rendered; the
book renders in about two minutes and every output file is byte-for-byte the same. The
workflow caches the binary under a key that includes the patch's hash. To build it locally:

```sh
git clone --branch v0.5.4 https://github.com/rust-lang/mdBook.git mdbook-src
git -C mdbook-src apply "$PWD/patches/mdbook-0.5.4-linear-page-render.patch"
cargo build --release --locked --manifest-path mdbook-src/Cargo.toml
```

Navigation pages live flat under `_nav/`, named by the hex of the directory path. A directory
deeper than about 125 bytes would give a name longer than the 255-byte file name limit once
mdBook writes it as HTML, so such a page is named `s-` and the SHA-256 of the path instead.

To reproduce a captured snapshot even if upstream HEAD has moved, add
`--upstream-sha <full-commit-SHA>` to `build-site.py`. The checkout must contain that commit's
complete history, including frozen-state additions.

Problem dossiers and reading notes open with YAML front matter, which CommonMark would show as
a run of prose between two rules. The prose preprocessor folds it, in memory, into a collapsed
"Metadata" block holding the YAML verbatim as code; the formula scanner treats it as metadata,
never math, for both the renderer and the release gate.

Formulas are handled by `scripts/render_katex.py`, an mdBook preprocessor that finds every
`$…$`, ``$`…`$`` and `$$…$$` span with the same scanner the verifier counts with (`scripts/math_scan.py`)
and renders them all once, in one Node process, with the KaTeX package pinned in
`package-lock.json`. That build-time render decides each formula's fate; the page receives
not KaTeX's HTML but the formula's TeX, in a `<span class="katex-source">`. A page with one
loads KaTeX's stylesheet, `katex.min.js` and `katex-page.js` from the site's own `katex/`
directory, which `scripts/build-site.py` copies from the pinned package together with its
fonts and license. `katex-page.js` (`scripts/katex_page.js`) renders every span in one pass
as the page loads, with the macros and options the build rendered with — Node loads the
same file — so a formula that rendered in the build renders the same in the browser. The
largest page, 6,165 formulas, takes about a second; without JavaScript the TeX stays visible.
It replaced mdbook-katex, whose embedded QuickJS runtime has a 256 KiB stack: a theorem page
with a few hundred nested `\left…\right` groups made it keep the source text, which the
release gate then refused. Commands from LaTeX packages that upstream quotes use and KaTeX
lacks (`\Tr`, `\tr`, `\mathds`, `\Tilde`, `\ketbra`, `\floor`, `\norm`, `\mbox`, …) are
defined in `scripts/katex_page.js`. A formula that still fails is retried with
Markdown-escaped backslashes undone (`\\mathcal` for `\mathcal`), and the page gets the TeX
that rendered; one whose only problem is a macro defined in the quoted paper (`\qc`, `\scrT`)
is marked for KaTeX's lenient mode, which shows that command's name in red; the log reports
how many. A formula KaTeX still cannot render is shown as its source, with a warning naming
the page.

The TeX passes through Markdown with every ASCII punctuation character and line break
written as a character reference, which Markdown decodes but never parses, so the page holds
the formula exactly (a `%` comment still ends at its line). The release gate holds it to
that: on every page it counts the source and fallback elements against the formulas in the
Markdown, checks that each element's text is its formula's TeX (no quote turned curly, no
`*` taken for emphasis, no `|` taken for a table cell), that every page with math loads the
three assets, and that `katex/` holds exactly the pinned package's files and the page script,
byte for byte.

Before rendering, the prose preprocessor escapes link-shaped mathematical notation such as
`mu_H[d](univ)` and standalone powered coefficient expressions such as
`[X^(m-1)](1-A)^m` or `[X^(m−1)](1−F)^m`, with ASCII or Unicode minus signs.
The latter requires a coefficient selector, an algebraic factor and an
immediately following power; URL and file-path characters do not qualify. It also escapes
any inline link whose destination cannot name a target: real links carry a scheme, an
extension, an anchor or a trailing slash, while `[1 ⊗ RED_κ](ρ)`, `[17/(70Z)](10/17)` or
`[x^{deg−j}](bracket)` have none. The transformation
runs in memory, leaving copied upstream Markdown intact, and preserves code and math regions.
Relative anchors are checked after rendering, as described next.

After mdBook renders, `render_source_links.py` turns relative anchors to existing,
unpublished upstream files (for example `.lean` source) into GitHub blob permalinks at
the SHA in the source and book provenance. Only exact paths to regular files in that Git
tree qualify; missing paths are never inferred from alternate extensions, with one exception:
a link to a Blueprint page missing from the snapshot (`Blueprint/D5/X.md`) points at its Lean
module (`D5/X.lean`) when that exact file exists. Published-page
navigation and local resources stay relative. Query strings and fragments are retained. Only
rendered anchor attributes change; copied upstream Markdown and all other HTML bytes stay
intact. An anchor whose relative target is malformed, leaves the site or names no file in the
book loses its `href`, with a warning naming the page. This step runs before Pagefind and the
release gate, which still rejects any other missing relative resource.

Then `render_page_sources.py` links each page back to GitHub. Every page projected from an
upstream Markdown file ends with a source panel: the file and commit at the captured SHA, its
history and blame at that SHA, the file on `dev`, its edit view, and the newest and oldest
mainline commits that changed it. Like the changelog, these follow first parents: one
`git log --first-parent --name-only --no-renames` pass over the published roots compares each
commit, pull request merges included, with its first parent, so the newest entry is exactly
where the snapshot's content of the file last changed on the mainline. The pass reads only
trees, which the partial clone holds. The panel is excluded from the Pagefind index.
Inline code that is exactly a Lean declaration ID (the resolution-record GID grammar, for
example `D5/S0/Certificates/GreathouseLogTwoFloorRefutation.result`) links to its module's
`.lean` file at the SHA when that exact regular file exists; code inside links, headings and
`<pre>` stays as it is. Navigation pages link their directory's tree at the SHA, and the
toolbar's GitHub button opens the upstream repository. Only the panel and the anchors around
linked code are added; every inserted URL is absolute, so the release gate's relative-link
checks are unchanged.

Every page repeats about 18 KB of mdBook template around its content, a fifth of the book.
`compact_pages.py` shrinks that part without changing what a page shows: outside `<main>`, each
inline Font Awesome icon becomes a reference into one shared sprite, `fa-icons.svg`, which
keeps the icons' license comment once; template HTML comments other than license comments
(`<!--! …-->`) are dropped; and line indentation is removed while every line break stays.
Content inside `<main>` is untouched. The release gate checks the sprite references like any
other relative resource.

Next, `search_titles.py` reads native rendered HTML head titles without changing the pages.
It preserves the full title, including mdBook's book suffix, and omits absent or blank titles.
The generated `search-titles-<digest>.json` is qualified by upstream SHA, generator revision
and build timestamp, validated against source/book provenance. The homepage embeds that same
identity before rendering. The map is generated only in the book and is never committed.

The homepage locates the book root from its loaded Pagefind UI asset and fetches that exact map
once before initializing search, with a two-second abort deadline. Missing, invalid, stale or
slow maps fall back to stock labels. A synchronous `processResult` copies only `meta.title`;
Pagefind still owns retrieval, ranking, links, excerpts, subheadings and text escaping.
The pinned Pagefind's public `raw_url` preserves literal site-relative filenames (including
Unicode, spaces, `%`, `#` and `?`), except that a terminal `index.html` becomes a slash.
Lookup reverses only that shortening when the map contains the file. No URL decoding, case
folding, Unicode normalization or processed-URL fallback is applied; unknown paths retain
their original labels. Root and project-prefix hosting share the same map keys.

Pagefind's segmentation language is pinned to `zh` while the mdBook page language stays `en`; the
two are independent knobs. Almost all Blueprint content is English, but a handful of upstream pages
contain Chinese terms, and `zh` segmentation is what makes those terms findable. Measured on the
real corpus, forcing `zh` costs nothing in English recall: `Knaster`, `Hausdorff` and `entropy`
return the same number of results under both settings, while Chinese terms such as `未入账` return
results only under `zh`.

For manual search verification, serve the build with
`python3 -m http.server --directory book 8000`, open the home page, and query one Chinese term that
actually appears upstream (for example `未入账`) and one English term (for example `Knaster`). Both
must return at least one result.

Unit tests need Python, Git and Node; use the test invocation and environment in
[.github/workflows/pages.yml](.github/workflows/pages.yml) as the reference:

```sh
python3 -m unittest discover -s tests -v
```

## External open problems

The generated root page `open-problems.md` lists every `Problems/<slug>.md` dossier — solved
ones newest freeze first and by slug within a day, unsolved ones by slug — with
any matching resolution markers in published Blueprint Markdown, a citation of the source
and the claim, both copied from the reading note's front matter. The citation has the
upstream acknowledgement shape — `authors (year). *title*. DOI: […](https://doi.org/…).
URL: <…>.` — with the DOI first and the URL second when the note holds both; the claim is
the note's one-line transcription of the source statement, not a checked quotation. Field
text is Markdown-escaped verbatim, so a `$…$` in a claim renders as text, not as math.
All three roots are published byte-for-byte and
included in the existing navigation and changelog. Dossier, Library note and theorem
links are repository-relative Markdown paths that mdBook rewrites to HTML. The DOI link
uses `doi.org` and the URL is the recorded one for sources such as OEIS; the snapshot commit
link remains at GitHub for provenance.

All three input trees are read with `git ls-tree` and `git cat-file` at the same
captured SHA, including during verification. The verifier independently regenerates
the page from those Git objects, compares its bytes, requires its HTML mapping, and
checks its rendered links. CI runs the Python tests before building the site.

The dossier parser accepts the current closed key set: `slug`, `bibkey`, `doi`,
`triage`, `motivation_gids`, plus optional `url`. Front matter must use UTF-8 without BOM or CR,
single-line scalars, and two-space block lists. A scalar is read the way the upstream
`YamlSubsetParser` reads it, so that nothing upstream accepts fails here: the remainder of the
line is trimmed; `null`, `~` and a blank remainder are null; `"…"` is JSON, falling back to the
raw inner text when it is not valid JSON; `'…'` is the inner text verbatim; anything else,
including `: `, `#`, quotes and flow characters, is the whole text verbatim. Only block-scalar
markers (`|`, `>` and their chomping forms), values that are not one canonical non-empty line
after decoding, and forbidden characters fail. Unsupported YAML syntax, missing or unknown
keys, duplicate keys, path/slug disagreement, and duplicate or out-of-order dossier
slugs are rejected. Each bibkey selects at most one regular Library note with
the current closed Library key set (also allowing optional `url`); a bibkey whose note is not
written yet is listed with the dossier's own DOI or URL and no claim. The note holds the source
identity: the entry cites the note, even where the dossier gives another version or anchor of
the same source (`…/abs/0910.0693v2` against `…/abs/0910.0693`). The `doi` key is required
but nullable (bare, `null` or `~`); each dossier and each note needs at least one of a non-null
DOI and a URL, and may carry both. Non-null DOIs must match `^10\.[0-9]{4,9}/\S+$`; journal
DOIs and arXiv DOIs are accepted. URLs must already be canonical absolute HTTPS URLs with a
host and without credentials. The retired `arxiv_id` key is rejected, including alongside `doi`.
Every Library field except nullable `doi` and `strata_touched` must be a nonempty scalar;
`strata_touched` may be an empty list (bare or `[]`) or a block list of scalars.
Dossier `motivation_gids` must still be a nonempty list of unique formal GIDs. Input documents reject
YAML-forbidden control characters, including NUL, even outside the front matter.
The reader implements the producer's line format, not general YAML: one `key: value`
per line, scalar values read as described above, and two-space block lists. Block
scalars, nested lists or mappings, and decoded values that are not one canonical
non-empty line are unsupported. Numbers and booleans remain text; unquoted `null` and
`~` represent null.
An H1 dossier title is optional in the producer contract. The page uses the dossier slug
when absent, matching navigation; empty or multiple H1 titles are rejected.

Resolution parsing recognizes standalone `scribe-open-problem-resolution-v1` HTML
comments with exactly `problem_slug`, `declaration_gid` and `resolution_kind`
(`proved` or `refuted`). The two-key shape is rejected; there is no compatibility
reader. `declaration_gid` must be a canonical formal GID with a declaration selector,
such as `D5/S1/Words/Sumfree/GreedyThreeSumfreeTwoParameter.conjecture17`.
Any occurrence of the reserved marker prefix must have valid syntax, version, and
payload, even in a Markdown code example. Slugs must exist in the dossier set. Distinct
member GIDs for one slug may appear on the same Blueprint page with the same kind;
repeated members, mixed kinds and a second source page are rejected. One slug counts
as one solved problem, while the marker count counts member records. Markers may follow
the producer's document/theorem order; the display remains ordered by dossier slug
within each section. A rejected dossier or reading note leaves its problems off the list, and a
rejected record is ignored; each is reported as a warning while the rest of the page is built.
Problem inputs that are not regular files directly under `Problems/` still stop the build.

These comments are records, not validated typed claims: ordinary narrative can emit
identical bytes. The page does not consume a Describe report, establish repository
validity, or validate Lean proofs. Each theorem link displays only the declaration name
(for example, `conjecture17`) and points to that member GID's Blueprint module page.
A record whose page or frozen-state file is missing from the captured snapshot is reported and
ignored. Upstream owns
the checks that a marker resolves uniquely to a currently frozen, theorem-like declaration.
No matching marker means this repository has no recorded resolution binding
in that Markdown snapshot; it says nothing about whether the problem is still open
in the world or was resolved externally.

"Frozen in repository" is the committer date (`YYYY-MM-DD`) of the first commit
adding each member's module frozen-state file, reachable from the captured snapshot. It is
neither a world-resolution date nor the date the binding was recorded. The module
path comes from each member GID: `D5/X/Y.theorem` maps to
`Blueprint/D5/X/Y.md` and `Golden/Frozen/state/D5/X/Y.lean.json`. This follows the segment-preserving Lean,
Scribe and Markdown address invariant in upstream's
[repository specification, sections 2.3 and A2](https://github.com/the-omega-institute/trureturing/blob/5c1f71b3b34d4946698510e141193aa32d0b8a5d/docs/develop/spec/golden-ledger-repo-spec.md).
Solved problems are ordered by their latest member freeze date. All dates come from one
pass over the state directory:

```sh
git log --diff-filter=A --diff-merges=first-parent --no-renames --name-only "$SHA" -- \
  ':(literal)Golden/Frozen/state/'
```

The oldest addition of each file supplies its date, including if the file was later
deleted and re-added; comparing merges with their first parent dates a file a merge added
while resolving a conflict. Because history is simplified for the directory rather than per
file, a date can differ from a per-file walk by about a day on unusual branch histories.
A file without a readable date is shown without one; Git failures still fail the build.
The workflow's non-shallow `fetch --filter=blob:none` retains this history, and its sparse
checkout of `Blueprint Problems Library Golden/Frozen/state` fetches the blobs the page reads
in one request. The same publication predicate selects source blobs, changelog paths and the
files whose bytes the verifier checks.

## License boundary

The MIT License in [LICENSE](LICENSE) covers **only the generator, configuration and workflows
written in this repository**. The upstream content shown on the built pages is fetched from
upstream at build time. Upstream currently provides an
[Apache-2.0 LICENSE](https://github.com/the-omega-institute/trureturing/blob/dev/LICENSE).
For a built snapshot, consult the license and any content-specific notices at the exact upstream
commit recorded in `provenance.json`. This repository grants no rights to that content and does
not sublicense it. KaTeX, Pagefind and their generated assets remain under their own licenses
and notices. See [NOTICE.md](NOTICE.md) for the full statement.
