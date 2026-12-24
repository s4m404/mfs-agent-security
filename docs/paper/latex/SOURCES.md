# Paper: LaTeX source

`main.tex` is the submission version of the paper, now for **SAFE-ML 2027**
(workshop at ICST 2027, deadline 4 February 2027). It was first written for
STALA 2027 on the NDSS template; on 24 December 2026 it moved to the plain
IEEE conference template (`IEEEtran.cls` v1.8b, the same class NDSS
distributes), without the NDSS first-page notice. Build with
`latexmk -pdf main.tex` (needs TeX Live with `texlive-publishers` for
`IEEEtran.bst`); figures come from `../figures/` and references from
`../references.bib`. `main.pdf` is the last build.

SAFE-ML limits: full papers up to 8 pages excluding references; appendices
count. The three appendices therefore come before the references, followed
by "Ethics Considerations" and the Acknowledgment (with the generative-AI
disclosure, where IEEE asks for it). Everything before the references
currently ends on page 8.

## Where the numbers come from

The text condenses the drafts in `docs/paper/`, which list the source of
every number:

| Paper section | Draft and sources |
|---|---|
| Abstract, I, VI, VII | `draft_sections_1_8_9.md` |
| II, III | `draft_sections_2_4.md` |
| IV, Appendix A, C | `draft_section_5.md` |
| V | `related_work.md` |
| Table II, Fig. 1 to 3 | `../figures/` (`scripts/make_figures.py`) |
| Table III | `../robustness.md` (`scripts/robustness.py`) |
| Appendix B (extra runs) | README, "Two extra runs" and "Extra runs: a newer open model family (Qwen3)"; raw runs on `groq-results` and `kaggle-results` (`2026-11-23_wallet_tool_qwen3_8b/`, `2026-11-23_qwen3_32b/`) |
| Wallet-tool rerun, 184 of 185 (IV-B) | README, "A poisoned tool from another app"; `kaggle-results`, `2026-11-23_wallet_tool_qwen3_8b/results_wallet_tool/` |
| 239 million MFS users | Bangladesh Bank, MFS comparative summary statement of January and February 2025 (`references.bib`, `bangladeshbank2025mfs`) |
| Question counts (35, 14 of 22) | `../question_coding.md` (keyword coding; the hand check of `../question_sample.csv` is still open) |

## Before submitting

- Confirm whether SAFE-ML review is anonymous. If yes, create the
  anonymised copy of the repository and put its link in `\repourl`; if
  not, put in the author block and the real repository link.
- Complete the generative-AI disclosure in the Acknowledgment (tool
  versions) and check that it describes how the paper was written.
- Keep everything before the references within 8 pages.
