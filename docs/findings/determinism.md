## 7. The embedding model is deterministic; the generation model is not


```
frozen cache vs live gemini-embedding-2 (186 message texts) : 1.000000
norm over all 247 cache vectors : min 1.000000  max 1.000000  mean 1.000000
```

Re-embedding the 186 distinct fixture message texts against the live endpoint
reproduces their committed cache vectors at cosine 1.000000 (the other 61 of the
247 cache entries are the 57 joined follow-up directives and 4 `EXTRA_TEXTS`;
see `examples/make_vectors.py`). That is what makes `CachedEmbedder` a
legitimate stand-in for the live substrate rather than an approximation of it.

## Against a substrate it had never seen, 2026-10-20

`(2026-10-20, db15425+wt, n/a, gemini-3.5-flash-lite built then revalidated
under gemini-4-argon)`

```
DRIFT: 5/5 probes moved
weekly_recap: pinned -> trial (auto-demoted)
```

The premise of the whole ladder is that a served model changes underneath a
running system, so a proof has to expire. Run here against a pre-release model
the repository had never used: every frozen probe moved, the re-validator fired,
and a PINNED agent was demoted to trial without a human in the loop.

**What this shows is that the mechanism runs end to end on a new substrate. It
does not show that the new substrate caused the drift.** Revalidating against
the UNCHANGED model already reports `DRIFT: 4/4 probes moved` and auto-demotes
(2026-08-30, `eca74ca`, `gemini-3.5-flash-lite`, docstring of
`get_fingerprint_llm` in `cle/llm_provider.py`), because a served model is not
deterministic at T=0. No same-model control was run on 2026-10-20, so the two
causes cannot be separated here. The figure does not say either that the new
substrate is worse: a better model moves a fingerprint exactly as a degraded one
does (BLUEPRINT §10). The demotion asks for a new proof; it judges nothing.

```bash
CLE_DEMO_STATE=/tmp/cle-drift CLE_MODEL_B=gemini-4-argon bash examples/full_loop.sh
# BILLS: builds on gemini-3.5-flash-lite, revalidates under gemini-4-argon (step 9)
```

The **generation** model is a different story: facets generated at T=0 vary
between runs, which is why every facet figure above is measured on one frozen
generation and says so.

**Measured, not asserted.** The cross-user bench was run **five** times over the
same 46 clusters, same corpus, same protocol. Recall at a matched false-positive
rate, facet-redacted. Run 4 is the generation the committed
`dashboard_level_2/data/crossuser_view.json` carries and the board renders; run 5
was drawn afterwards as a check and did not replace it:

| budget | run 1 | run 2 | run 3 | run 4 | run 5 | spread |
|---|---:|---:|---:|---:|---:|---:|
| 10.1% FP | 75.0 | 76.4 | 71.4 | **69.3** | 74.3 | 7.1 points |
| 1% FP | 32.1 | 27.9 | 18.6 | **23.6** | 30.0 | **13.5 points** |
| the text baseline, same runs | 90.7 | 90.7 | 90.7 | **90.7** | 90.7 | identical to the decimal |

Run 5 landed inside the range the first four had already drawn at both budgets,
which is the useful thing about it: five draws have not widened the spread, so
the 7.1 and 13.5 are starting to look like the size of the effect rather than an
artefact of too few samples. The text baseline reproduced to the decimal a fifth
time.

**The spread depends on the error budget chosen, and that is not a defect in
itself.** It is 7.1 points at 10.1% false positives and 13.5 at 1%: a property of
the operating point, read at the budget whoever deploys the layer sets. What it
does require is that a deployment freeze its facets once and reuse them, so a
lifecycle decision is never re-rolled by a new draw - which the engine does by
construction, since a facet is generated at the agent's birth and never
regenerated (`docs/CAPABILITIES.md` §12).

Pinning key: `(2026-09-02, eca74ca+wt, google:gemini-embedding-2:768, n/a)` for
the determinism block; `(2026-09-08, f39c631+wt,
bigquery:gemini-embedding-001:768, gemini-flash @ T=0)` for the five runs.

```bash
uv run python examples/bigquery/space_identity.py          # the determinism block
uv run python examples/bigquery/facet_crossuser_bench.py   # one run of the five; BILLS
```

---
