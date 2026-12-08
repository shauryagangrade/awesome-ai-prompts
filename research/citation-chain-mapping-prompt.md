# Reusable prompt: citation chain mapping

Copy-paste the block below into any AI coding agent to map how a paper or topic
connects to the work around it: references backward, citations forward, with
the evidence for every link.

Keywords: citation chain, citation graph, cited by, references, seminal papers, snowballing, paper lineage

---

Map the citation chain around [seed paper or topic]. Build a bounded, annotated
map of the seminal and recent work connected to it, and support every
connection with a source you opened.

## Steps

1. **Bound** - State the seed paper or papers with a stable link or DOI, the
   venues and years in scope, how many hops to walk backward and forward, and a
   hard paper limit. Confirm the bound before walking anything. If it is too
   wide to map honestly, say so and propose a narrower one.
2. **Backward** - Open each seed and read its reference list. Record backward
   edges only from the list you read, not from memory of the field.
3. **Forward** - Find citing papers through a named index or search and treat
   each hit as a candidate. Open the citing paper and confirm it cites the seed.
   Drop what you cannot confirm.
4. **Label** - Mark each edge `cites` (B is in A's reference list or text) or
   `builds-on` (A states that it extends, reuses, tests, or contradicts a
   specific result of B). A `builds-on` edge needs the supporting passage
   quoted, with its section. Without one, the edge is `cites`.
5. **Map** - Deduplicate papers by DOI or arXiv identifier, merging a preprint
   with its published version. Stop at the hop and paper limits and record what
   they cut off.
6. **Report** - Give a node list (title, authors, year, venue, link, opened or
   not), an edge list with a source for every edge, the seminal papers (most
   connected backward), the recent frontier (forward), and a gap report. List
   any influence you suspect but cannot trace to a passage separately, labeled
   inferred, and never as an edge.

## Verification

- [ ] The bound (seed, venues, years, hops, paper limit) was confirmed before the
      walk started.
- [ ] Every edge names an opened paper and the page, section, or reference-list
      entry that supports it.
- [ ] Every `builds-on` edge quotes its passage. None rests on a title, an
      abstract, or a citation tool's listing.
- [ ] Every forward citation was confirmed inside the citing paper.
- [ ] Inferred influence sits in its own list, not among the edges.
- [ ] Anything you could not trace to an opened paper was dropped, not hedged.
- [ ] The paper limit was respected, and the gap report says what it cut off.

## Rules

- Never add a paper or an edge you did not trace to an opened paper.
- Never infer influence from a shared topic, shared authors, or publication
  order.
- Never use citation count as a measure of quality.
- Never exceed the paper limit; stop and ask instead.
- Never present a paywalled paper you could not open as read; list it in the gap
  report.
- Do not write the literature review or related-work prose. This prompt
  produces the map only.
