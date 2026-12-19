# PROJECT-LOG — molverdict

## 2026-12-17 — v0.1.0 built and tested (not yet pushed)
- What: SMILES to molecule structure picture + formula/mass. Pure Rust zero-crate binary (507 KB),
  JSON spec in, PNG + JSON verdict out, MCP server (`draw_molecule`),
  agent skill, fixtures, demo example with picture.
- Spec source: `~/workspace/research_notes/tomorrow-10-tools-20261217/`
  (name verified free 2026-12-16, see NAME-CHECK.md).
- Shared core with the other nine tools: minimal JSON parser, PNG encoder
  (own DEFLATE), RGB canvas, stroke font. Domain logic in `src/main.rs`.
- Tests: demo 3x byte-identical; broken spec exits 2 cleanly; edge cases:
  O -> H2O [pass]; C -> CH4 [pass]; c1ccccc1 -> C6H6 [pass]; CC(=O)Oc1ccccc1C(=O)O -> C9H8O4 [pass]; CCO -> C2H6O [pass]; unclosed ring -> error [pass]; carbon 5 bonds -> valence warning [pass].
  Demo picture visually verified.
- Problems fixed during build: see session notes in the 2026-12-17 test
  report (shared-core PNG compression, domain fixes per tool).
- Current state: complete locally, ZIP ready in ~/workspace/your_files/.
  NOT pushed to GitHub, NOT published on Agensi — waiting for the user's
  confirmation after the test report (test-first-then-push rule).
- Next step: user confirms -> create GitHub repo, push, publish on Agensi,
  add website card.
- 2026-12-17 published: GitHub https://github.com/3447nazmul/molverdict (SEO description), Agensi submitted pending review, website card live (34 tools & skills).
