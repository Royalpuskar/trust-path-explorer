# Trust Path Explorer — Devpost submission draft

**Not submitted. Deadline: December 11, 2026, 6 PM PST.** Official rules: https://relate.devpost.com/rules

## Copy-ready details

**Title:** Trust Path Explorer

**Tagline:** Reveal software evidence gaps and contradictory attestations hidden in indirect dependency paths.

**Inspiration:** A one-hop inventory misses transitive dependencies. Even where attestations exist, they can conflict, giving reviewers false confidence.

**What it does:** Uses the real embedded Relate 1.1.0 database to seed a synthetic dependency graph and run bounded Cypher traversal. Produces a script-free HTML report with an SVG graph and accessible textual evidence. Flags passing evidence, failed evidence, contradictory records and missing evidence. Compares direct dependencies with graph-discovered indirect dependencies.

**Built with:** Python, relate-db==1.1.0, Cypher, standard HTML/SVG, unittest. Local synthetic data only; no external LLM or API key.

**Challenges overcome:** Multiple paths can repeat the same evidence. The program retains raw rows and deduplicates equivalent evidence ID/verdict entries in summaries. Two synthetic fixtures test cycles, duplicate paths, unreachable components and conflicting pass/fail claims.

**Evidence:** https://github.com/Royalpuskar/trust-path-explorer/actions/runs/45034716966 (five passing engine-backed tests, head fbb2e87b). Current working candidate: https://github.com/Royalpuskar/trust-path-explorer/tree/hackathon/relate-runtime

**Limitations:** The report is generated locally and is not a hosted, interactive agent service. It is not evidence of publisher authentication or production integrity.

**AI use:** ChatGPT materially assisted design, source drafting, tests and documentation. Entrant must independently review code, copyright, authenticity and this submission. Do not claim fully human-only authorship.

## Judge setup and real demo

Use Python 3.9+; clone the public repository, check out branch hackathon/relate-runtime, then:

    python -m pip install -r requirements.txt
    python -m unittest -v test_explore
    python report_html.py > trust-report.html

Open trust-report.html in a browser. Generate the alternate fixture:

    python -c "from explore import explore; from report_html import render; print(render(explore('alternate')))" > alternate-report.html

Suggested 90-second **real screen recording**: (0–20s) problem; (20–35s) run actual tests and report command; (35–70s) open report showing application -> parser -> codec, missing utility evidence, codec contradictory evidence and the direct-only baseline; (70–90s) show alternate fixture's cycle/multiple paths and explain limits. Record actual program output; no fake footage. A public working demo URL can replace the video if truly working and accessible.

## Final submission blockers (entrant)

- [ ] Confirm eligible adult, register on Devpost, and select this contest.
- [ ] **REQUIRED:** set exact GitHub topic relate via repository About > gear > Topics. GitHub returned topics [] on December 10, 2026.
- [ ] Review and authorize merge of the working PR if desired; main currently lacks the candidate. Otherwise explicitly submit its public branch.
- [ ] Record a genuine video (up to 2 min), or provide a real working demo link; take screenshots if useful.
- [ ] Verify third-party rights, choose a license if desired, and disclose AI use.
- [ ] Submit project title, description, repo link, exact setup, demo and technologies on https://relate.devpost.com/ before deadline; save the Devpost confirmation URL.

**No Devpost submission or award is claimed.**
