# Public Lane

This lane contains publishable material derived from the internal workflow. It is meant to be useful for clients, processors, appraisers, developers, contractors, and homeowners without exposing client evidence or internal-only judgment notes.

## Rules for this lane

- Keep it educational and reusable.
- Do not include case-specific data.
- Do not include internal escalation heuristics that would be misleading without engineering context.
- Prefer clear checklists, glossaries, and guide content over internal process jargon.
- Photos only when the owner has cleared them for publication. No address, HUD label, serial number, face, or license plate. Location data removed. Publish a prepared copy, never the original file.

## Current assets

- **`foundation-visual-guide.md`** — **Start here.** Scrollable visual reference with cross-section diagrams of all four foundation types and a decision flowchart. Best way to quickly understand what each system looks like.
- `foundation-visual-guide.jsx` — Interactive React version of the visual guide with tabbed diagrams. Suitable for embedding on a web page; the FHA-status language is kept in sync with the markdown guides and SVG flowchart.
- `foundation-systems-guide.md` — Comprehensive guide to HUD foundation types with classification details, visual descriptions, real-property implications, and inspector verification items for each type.
- `foundation-type-identification.md` — Layman-friendly field identification guide. Walks the reader through identifying which foundation type is present using outside and underside visual cues.
- `inspector-verification-guide.md` — Pass/fail verification checklists organized by foundation type for field inspectors, site techs, and reviewing engineers.
- `remote-evidence-checklist.md` — Checklist for clients and processors preparing a remote review evidence package.
- `glossary.md` — Expanded glossary of HUD-specific manufactured home foundation terms, sourced from 24 CFR 3285.5 and the PFGMH.
- `examples/` — Labeled photo examples, one page per foundation type. First one: `examples/steel-piers-on-slab.md`.
- `calculator.md` — Link to the companion manufactured-home foundation calculator repo.
- `crawlspace-trainer.html` — Interactive first-person 3D crawlspace training tool (pier-and-anchor system). Walk the underside of a double-wide, identify components, and run find-the-deficiency inspection drills.

### Diagrams

The `diagrams/` folder contains standalone SVG cross-section illustrations:

- `diagrams/identification-flowchart.svg` — Decision tree for identifying foundation type
- `diagrams/pier-and-anchor.svg` — Pier and anchor system cross section
- `diagrams/crawl-space.svg` — Crawl space foundation cross section
- `diagrams/slab-on-grade.svg` — Slab-on-grade foundation cross section
- `diagrams/basement.svg` — Basement foundation cross section
- `diagrams/steel-piers-on-slab.svg` — Steel piers on a slab, across the home and along it
