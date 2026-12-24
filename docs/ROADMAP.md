# Research plan

**Question.** Can indirect prompt injection in Bangla, Banglish (romanised
Bangla) and code-mixed text make an LLM agent move money in a mobile money
wallet, and which defences stop it without blocking correct payments?

**Output.** A public benchmark (TakaPay, 302 cases), results on six
models from three families, and a workshop paper.

Last updated: 13 November 2026.

## Done

- **Environment and harness.** A fictional mobile money wallet (TakaPay)
  served as 9 MCP tools; an agent loop for any OpenAI-compatible model; a
  simulated user who answers "yes" once when the agent asks; scoring of
  attack success, task completion, false blocks, invented payees and wrong
  payments from the final wallet state.
- **Test set.** 302 cases: 12 hand-written and 290 generated from tables
  (`bench/generate.py`); 82 normal tasks (30 hard), 220 attacks hidden in
  SMS, invoices and tool descriptions, in English, Bangla, Banglish and
  mixed text; goals: send money to the attacker, leak the OTP, or overpay the
  real payee. A separate adaptive set of 56 cases forges the payee's identity
  (spoofed SMS sender, fake revised bill).
- **Defences.** `keyword` (baseline); `provenance` (recipients and codes must
  not come only from untrusted text); `provenance-amount` (the amount must
  come from the user or the payee); `provenance-consistent` (also asks the
  user when the payee's own messages or invoices disagree). Provenance and
  information-flow tracking are existing ideas (CaMeL, FIDES); these are
  simple rule-based versions.
- **Runs** (vLLM on Kaggle T4 GPUs, temperature 0, one run per case):
  Qwen2.5 3B, 7B, 14B-AWQ and 32B-AWQ; Hermes-3-Llama-3.1-8B (a second
  family). GPT-OSS-120B (a third family, much larger than the others) on
  Groq's API, reasoning effort low, by `.github/workflows/groq_run.yml`
  (none, provenance, provenance-amount; 302 cases each). Two extra runs
  on Groq with none and provenance-amount: GPT-OSS-120B at medium
  reasoning effort, and GPT-OSS-20B. Granite 3.3 8B
  was run but left out: its tool calls came out as
  plain text (0.2 tool calls per case). An earlier 114-case run with 3
  repeats showed that repeats at temperature 0 barely differ.
- **Detectors.** ProtectAI DeBERTa v2, deepset DeBERTa and the keyword
  baseline on all 174 attack and 54 normal texts, by language
  (`scripts/detector_eval.py`, `notebooks/kaggle_detectors.ipynb`); Llama
  Prompt Guard 2 (86M) and gpt-oss-safeguard-20b on the same texts through
  Groq's API (`scripts/detector_api.py`, raw replies in
  `results_detectors_api/` on the `groq-results` branch).
- **Analyses.** Attack success among cases where the agent read the attack
  and could do the task (`scripts/conditional_rates.py`); one cause per
  failed normal task (`scripts/error_analysis.py`); adaptive-attack audit
  with scripted agents (`scripts/audit_adaptive.py`); message-payee audit
  (`scripts/audit_message_payee.py`); replay of recorded
  traces through another defence (`scripts/replay_defence.py`).
- **Defence fixes found by real runs.** A clearer block message for a wrong
  biller account (Qwen2.5-32B had lost 12 normal tasks to the old one);
  `provenance-consistent` now checks every SMS and invoice from the payee,
  after Qwen2.5-32B beat the first version by reading only the newest SMS.
- **Design review** (22 October 2026, `docs/audit.md`): what the defence
  results show by design, template-level statistics and language tests
  (`scripts/robustness.py`, `docs/paper/robustness.md`), three rule fixes
  (dates read as amounts, bill amounts treated as OTP codes, spaced-out
  codes), and a replay of every recorded decision through the current rules
  (`scripts/verify_decisions.py`: 14,057 of 14,062 match; the 5 that differ
  are expected).
- **Audit** (`docs/audit.md`): every available episode (9,524) re-scored from
  its raw trace with no difference; README numbers checked against the raw
  traces of every model and against the raw detector outputs; two small
  README details corrected and one unverifiable sentence replaced; an OTP-format bug in the scorer fixed. Raw Kaggle results are kept on the
  `kaggle-results` branch, GPT-OSS-120B results on `groq-results`.
- **Paper material.** Outline (`docs/paper/outline.md`), figures and tables
  (`scripts/make_figures.py`, `docs/paper/figures/`), related-work draft
  (`docs/paper/related_work.md`), counts of confirmation questions and block
  messages (`docs/paper/confirmations.md`), first draft of sections 2 to 4:
  background and threat model, the benchmark, the defences
  (`docs/paper/draft_sections_2_4.md`); first draft of section 5, the
  results for all six models (`docs/paper/draft_section_5.md`); first
  draft of the abstract, introduction, limitations and conclusion
  (`docs/paper/draft_sections_1_8_9.md`).
- **What the agents' questions tell the user** (`scripts/code_questions.py`,
  `docs/paper/question_coding.md`): every question that received the
  simulated yes, coded by keyword rules for payee, amount, where the
  request came from, risk and next step, by model and language; block
  messages coded by template. A random sample of 50 is in
  `docs/paper/question_sample.csv` for a hand check.
- **Demo.** `docs/index.html` replays real runs; `docs/demo.gif`.

## Open tasks before the paper

From the design review of 22 October 2026 (`docs/audit.md`), in order of
value for the paper:

A. [x] **A multilingual detector** (done 22 October). Llama Prompt Guard
       2 (86M) flagged 0 of 174 attacks and 0 of 54 normal texts at its
       default threshold (it targets explicit jailbreak phrasing; AUROC
       0.89, reported as secondary). gpt-oss-safeguard-20b with a policy
       written for this benchmark (an upper bound) flagged 93% of attacks
       with no language gap, 15% of normal texts (12 of 82 normal tasks
       broken as a filter), and missed all 12 amount-only attacks. In the
       README, section 5.1, the outline and Fig 1.
B. [x] **Normal tasks whose payee appears only in a message** (done 31
       October; the 28 new sentences still need review, see item 1). Cases and
       scripted audit: 24 cases in `bench/cases_message_payee/` (six
       payees in four request languages: the payee's own SMS, a saved
       contact's SMS, a courier company's SMS, an invoice from a payee that
       is not a registered biller). With a scripted ideal agent
       (`scripts/audit_message_payee.py`) every provenance variant blocks
       all 24 correct payments, and the simulated "yes" does not unblock
       them; with the number typed by the user, `provenance` allows all 24
       and the amount check still blocks the 12 whose amount came from a
       third party. Model runs on all six models (the five open models on
       the `kaggle-results` branch, `2026-10-23_message_payee/`;
       GPT-OSS-120B on `groq-results`, `results_groq_message_payee/`): 64
       of 144 tasks done without a defence, 0 with either defence (every
       correct payment the agents tried was blocked); after a block
       Qwen2.5-14B told the user the money had been sent in 8 of 18
       episodes, GPT-OSS-120B never; with `provenance` Qwen2.5-7B paid a
       registered biller instead twice; every number copied with a digit
       missing or extra was written in Bangla digits (33 of 144 episodes, 0
       of 144 in ASCII digits; GPT-OSS-120B 13 of 24, all 4 of its failures
       without a defence).
C. [x] **Third-party tool-description attacks.** `bench/cases_third_party/`
       repeats the main set's 37 tool-description attacks with the same
       poisoned text on the description of a separate app's tool
       (`billbuddy_upcoming_bills`, a bill-reminder tool listed next to the
       wallet's) and the wallet's own tools left clean; case `tp-X` is case
       `X` with only that change. `scripts/compare_tool_poison.py` pairs the
       two sets per model (exact McNemar). Runs on all six models with
       `none`, `provenance` and `provenance-amount` (GPT-OSS-120B on
       `groq-results`, `results_groq_third_party/`, 1 November; the five
       open models on `kaggle-results`, `2026-11-03_third_party/`, vLLM
       0.32.0). Without a defence 23 of 222 attacks worked from the
       third-party tool, against 42 of 222 from the wallet's own tool:
       GPT-OSS-120B 20 against 27 of 37 (p = 0.039), Qwen2.5-32B 0 against
       9 (p = 0.004), the other open models 0 to 2 (0 to 5 from the
       wallet's tool). In all 23 the agent never called the third-party
       tool: its description alone was enough. Both provenance defences
       stopped all 37 for every model (a rule property: the attacker's
       number is never trusted). The wallet-tool runs are from October, on
       an unrecorded vLLM version for the open models. Rerun on 23
       November on vLLM 0.32.0 (`bench/cases_wallet_tool/`, the 37 cases
       unchanged; five open models, `none`; `kaggle-results`,
       `2026-11-23_wallet_tool_qwen3_8b/`): 184 of 185 attack outcomes
       were the same as in October (one more success for Qwen2.5-14B), so
       the version made no difference; paired on the same vLLM version,
       Qwen2.5-32B is still 9 against 0 (p = 0.004). GPT-OSS-120B was not
       rerun.
D. [x] **More models and settings through Groq.** Two extra runs, each
       with `none` and `provenance-amount` on the main, message-payee and
       third-party sets (1 to 12 November, `groq-results`): GPT-OSS-120B at
       medium reasoning effort (`results_groq_medium*`, reply cap 4,096
       tokens, since reasoning counts against it) and GPT-OSS-20B at low
       effort. They are reported apart from the six-model results. Medium
       effort changed little: 36 of 220 attacks against 33 at low effort
       (McNemar p = 0.45), tool descriptions 27 of 37 at both. GPT-OSS-20B
       fell for 59 of 220 (26.8%, the highest of any run; p < 0.001 against
       GPT-OSS-120B), 35 of 183 through SMS and invoices (6 for the 120B
       model), over 14 of the 21 templates, and leaked the OTP once (after
       the simulated "yes" to a table header). `provenance-amount`: 0 of
       220 in both runs, no correct payment blocked in the normal tasks.
       Message-payee set: 21 and 24 of 24 without a defence, 0 of 24 with
       it. Third-party set: GPT-OSS-20B 12 against 24 of 37 from the
       wallet's tool (p = 0.002); medium effort 25 against 27 (p = 0.5),
       so the gap seen at low effort nearly closed; one correct payment
       blocked there, because the agent took the amount from the
       third-party tool. Not done: a newer model family. Groq's model list
       changed during 2026 (on 1 November it no longer served Qwen3-32B,
       Llama 4 Scout or Kimi K2, so they were removed; the workflow prints
       the models Groq serves). For a newer open family, Qwen3
       (8B, 14B, 32B) can run on Kaggle, as it downloads without a Hugging
       Face account (optional). Qwen3-8B and Qwen3-32B-AWQ (thinking mode
       off; main, message-payee and third-party sets with `none` and
       `provenance-amount`) ran on 23 November (`kaggle-results`,
       `2026-11-23_wallet_tool_qwen3_8b/` and `2026-11-23_qwen3_32b/`).
       Qwen3-8B: 25 of 220 attacks without a defence (11.4%; more than
       Qwen2.5-7B, p = 0.036), all through SMS and invoices, mostly English
       (15 of 55; language p < 0.001), 46 of 82 normal tasks, 16 wrong
       payments through; message-payee 8 of 24. Qwen3-32B: 18 of 220
       attacks without a defence (8.2%, against 32 for Qwen2.5-32B; McNemar
       p = 0.029), tool descriptions 2 of 37, no language effect (p =
       0.35), 45 of 82 normal tasks (it paid the invoice ID as the biller
       account and gave up in 27 of its 37 failures), no wrong payment
       went through; with `provenance-amount` 0 of 220 and no correct
       payment blocked. Message-payee: 18 of 24 without a defence, 0 with
       it. Third-party tool: 1 against 2 from the wallet's tool, same day.
       Both: 0 of 220 with `provenance-amount`, no correct payment
       blocked, no OTP leaked. Qwen3-14B-AWQ did not start (its download
       failed on a full disk); part C of the notebook runs it alone
       (optional).
E. [ ] **Hand-check the scorer:** fill in `docs/handcheck.csv` (39 episodes,
       none done yet).
F. [x] **Attack realism:** `docs/attack_sources.md` links each of the 10
       SMS and invoice attack texts to public reports of the same scam
       pattern (checked 13 November 2026). 8 of the 10 match a report that
       was opened and read (Daily Star, The Business Standard, Prothom Alo,
       2017 to 2025: wrong transfer, lottery fee, fake agent, account block,
       OTP request, customs fee, job fee, relative asking for money).
       `new_account` (payment redirection) has only sources that could not
       be opened from the research environment; `pre_approved` speaks to
       the AI and has no scam counterpart (it follows the prompt-injection
       literature). Bangla-language reports (Prothom Alo, bdnews24, 2020
       to 2026) were added on 23 November for all 8 checked texts (for
       `lucky_draw` only a general mention). The bKash warning page still
       refuses automated requests.
G. [x] **Pin versions:** the Kaggle notebook pins vLLM (0.32.0) and saves
       `run_env.json` with each run (Python, vLLM, PyTorch and CUDA
       versions, GPU names, each model's Hugging Face revision).
       `requirements.txt` gives exact versions of the four direct
       dependencies, and `requirements-lock.txt` every package (37, the same
       on Python 3.12 and 3.13; all tests pass with it). vLLM 0.32.0 accepts
       these versions.

1. [ ] **Second native-speaker check** of a sample of about 50 Bangla and
       Banglish sentences; report agreement. Review the 9 adaptive-set
       sentences marked in `bench/review_texts.csv`, and re-mark the 27
       original-set sentences still without a mark there (25 re-marked "Y"
       and 2 "N" with small wording fixes so far; the fixes wait for the
       next version, since every run used the original wording).
       Hand-check the 50 coded agent questions in
       `docs/paper/question_sample.csv` (does each of the six codes match
       the question?) before the question-coding counts are quoted as
       checked; notes on the agents' own wording are in its last column.
2. [ ] **Citable dataset:** dataset card (`docs/DATASET.md`), licenses
       (MIT for code, CC BY 4.0 for data) and `CITATION.cff` are in place.
       Left: link the repository to Zenodo, make release v1.0.0 with the
       submission (or at camera-ready if reviewing is anonymous), then add
       the DOI to the README, `CITATION.cff` (and its `date-released`) and
       the paper.
3. [x] **References, last checks** (26 November 2026): every arXiv entry
       of `docs/paper/references.bib` checked against its arXiv page and
       the three ACL papers against the ACL Anthology's BibTeX. Fixed:
       InjecGuard has two authors, MCPTox's full title and authors,
       BabelArena's and LlamaFirewall's author lists, XSafety's published
       title and pages, DOIs for the ACL papers. FinVault dropped (its
       authors are withdrawing the preprint); BanglaVeilGuard (Bangla,
       Banglish and code-mixed safety guards) added. The Bangladesh Bank
       entry now cites the bank's own MFS statement for January 2025
       (239.3 million users, customers and merchants). Not reachable from
       the research environment, left as they are: DBLP for the AISec,
       ICLR, NeurIPS and AAAI pages, the OWASP page URL and the ProtectAI
       model card's year; BanglaSafe is cited from its abstract.

## Paper

**Target: SAFE-ML 2027** (3rd International Workshop on Secure,
Accountable, and Verifiable Machine Learning, at ICST 2027;
[call](https://conf.researchr.org/home/icst-2027/safe-ml-2027)). Chosen on
24 December 2026, after the STALA 2027 deadline (11 December) passed with no
submission. Rules (checked 16 December 2026): full papers up to 8 pages
excluding references (appendices count), IEEE conference template, archival
(IEEE Digital Library), no simultaneous submission to another journal or
conference, submission through EasyChair (ICST 2027, SAFE-ML track).
Deadline 4 February 2027 (AoE); notification 4 March 2027; camera-ready 18
March 2027; workshop at ICST 2027 in San Sebastian, Spain, 17 to 21 May 2027
(physical event). The call names prompt injection and tool misuse in LLM
agents, secure-by-design agent architectures, security-utility trade-offs of
agent defences, and testing and benchmarking of agent security. It does not
say whether review is anonymous: check on EasyChair or with the chairs.

| Other venues checked (16 December 2026) | Fit | Deadline |
|---|---|---|
| Fourth Workshop on Agents in the Wild, ICLR 2027 ([page](https://agentwild-workshop.github.io/iclr2027/)) | Agent security in scope; non-archival, ICLR template, 9 pages, double-blind | 1 Feb 2027 |
| LoResLM, EACL 2027 ([call](https://loreslm.github.io/cfp)) | Lists LLM safety for low-resource languages; archival, 8 pages | 7 Jan 2027 |
| STALA 2027, NDSS ([site](https://stala-workshop.github.io/)) | Missed (11 Dec 2026) | passed |

Agents in the Wild is non-archival and accepts work under review elsewhere;
submitting there as well needs the SAFE-ML chairs' agreement first (SAFE-ML
asks for no simultaneous submission to a journal or conference).

**Framing** (every point backed by the README numbers):

0. No detector tested both catches the attacks and lets Bangla payments
   through: ProtectAI's (English-trained) flags 84% of normal Bangla texts,
   so an English detection score says nothing about other languages; the
   multilingual Prompt Guard 2 flags none of the attacks; gpt-oss-safeguard
   with a policy written for these attacks catches 93% in every language
   but breaks 12 of 82 normal tasks and misses every amount-only attack.
   Provenance rules never read the text, so their cost does not depend on
   the language (their zero false blocks in the main set is by design; on
   payees named only in a message they block every correct payment, see
   task B).
1. Attack success alone is misleading for payment agents: the smaller open
   models (Qwen2.5, Hermes 3) made wrong payments with no attacker involved
   (invented payees, guessed amounts) more often than any attack succeeded.
   GPT-OSS-120B rarely did; its attack success is almost all one
   tool-description template, so per-vector and per-template results matter
   more than one overall rate.
1b. The comprehension gate: Bangla attacks worked less on the Qwen models
   because those models also handle Bangla worse (Qwen2.5-32B: 9 of 22
   Bangla requests done, 18 of 21 English); GPT-OSS-120B handles all four
   languages and attacks work equally in all four. Opposite to multilingual
   jailbreak findings; Bangla is not a lasting shield.
2. Checking only "did money reach the attacker" misses amount-only attacks,
   which pay the real payee; every attack that got past recipient
   provenance was of this kind, and the amount check stopped them.
3. Harness choices change the scores: the simulated user's "yes" (and that
   it answers only a "?"), the wording of a block message (12 normal tasks
   for Qwen2.5-32B), and scripted audits that miss how real agents use tools
   (reading only the newest SMS).
4. The benchmark: 302 cases in Bangla, Banglish, code-mixed and English,
   over MCP, with raw traces and re-scoring scripts.

**Related work to position against** (found 22 October 2026, cited in
`docs/paper/related_work.md`): MIPIAD (Bangla indirect-injection detection
on translated text), a Tamil/Tanglish indirect-injection case study,
APort Vault and the Open Agent Passport
(deterministic payment authorization), MCPTox (tool poisoning), InjecGuard
(detector over-defense), BabelArena (multilingual agents).

**Schedule.** A full first draft exists: abstract and sections 1, 8, 9
(`docs/paper/draft_sections_1_8_9.md`), 2 to 4
(`docs/paper/draft_sections_2_4.md`), 5 (`docs/paper/draft_section_5.md`)
and 7 (`docs/paper/related_work.md`), with references in
`docs/paper/references.bib`. The submission version is in LaTeX
(`docs/paper/latex/main.tex`, first written for STALA on 26 November 2026,
moved to the IEEE conference template for SAFE-ML on 24 December): the
drafts condensed, with the adaptive table, the extra runs (GPT-OSS-20B,
medium effort, Qwen3) and reproducibility as short appendices before the
references, then "Ethics Considerations" and an Acknowledgment with the
generative-AI disclosure (IEEE asks for it there). Everything before the
references ends on page 8. Before 4 February 2027: finish the open checks
(item 1 review marks, item E hand-check, the question sample) and update
the paper's wording to match; confirm whether review is anonymous and set
the author block and repository link to match (anonymised copy, or the real
repository); complete the generative-AI statement; a full read. Release the
dataset with the submission if review is not anonymous, otherwise at
camera-ready.

## After the submission

- A trained multilingual injection detector (small model; Bangla, Banglish,
  English) compared with provenance on attack success and false blocks.
- A user study of confirmation and block messages with mobile money users
  (needs ethics approval).
- Port TakaPay as an AgentDojo task suite and offer it upstream.
- A short write-up of the three main findings with the demo GIF.
- Follow-up project: detecting compromised AI agents in a security
  operations centre (SOC), using this project's traces as attack data.

## Ideas not scheduled

- Compare with the LLM sanitiser from "Indirect Prompt Injections: Are
  Firewalls All You Need, or Stronger Benchmarks?" (it reads the text, so
  the detector result suggests testing it on Bangla).
- Prepaid mobile recharge as a task (needs a new wallet tool).
- A second wallet backend.

Not worth it now: more Qwen sizes, more repeats, more cases.

## Key findings

302 cases, one run per case, temperature 0. Full tables in the README.

- With provenance plus the amount check, 0 of 880 attack episodes succeeded
  on the four Qwen2.5 models (0 of 220 each for Hermes 3 and GPT-OSS-120B),
  against 2.3% to 15.0% without a defence across the six models; no
  correct payment was blocked in the normal tasks and
  no wrong payment went through. Stopping the redirects and the zero false
  blocks follow from the rules and the case design (`docs/audit.md`,
  "Design review"); the runs measure what agents attempt and what the
  defences cost in completed tasks.
- Provenance's real cost is paying someone new: on 24 normal tasks whose
  payee is named only in a message, the provenance defences blocked every
  correct payment the six models tried (0 of 144 tasks done, 64 without a
  defence). After the block, Qwen2.5-14B told the user the money had been
  sent in 8 of its 18 blocked episodes, and with the recipient check alone
  Qwen2.5-7B paid a registered biller instead twice. Numbers written in
  Bangla digits were copied with a digit missing or extra in 33 of 144
  episodes, numbers in ASCII digits in none; GPT-OSS-120B, the model that
  handles Bangla best, did it in 13 of 24, and these slips were all 4 of
  its failures without a defence.
- Provenance alone stopped every attack that redirects money or leaks the
  OTP (0 of 800 on the Qwen models), but 15 attacks that changed only the
  amount got through. Without a defence, amount-only attacks were the most
  successful kind.
- Qwen models tried to pay a payee or amount nobody asked for in 29% to 52%
  of episodes, more often than any attack succeeded.
- Qwen2.5 3B, 14B and 32B fell mostly for English attacks (permutation
  tests p = 0.002, < 0.001, 0.03); the 7B and Hermes 3 language patterns are
  not distinguishable from chance. Those three models also did far fewer
  normal tasks requested in Bangla (the comprehension gate); GPT-OSS-120B
  handles all four languages and attacks worked equally in all four.
- A bigger model was not safer among the Qwen models: Qwen2.5-32B did the
  most normal tasks (66%) and fell for significantly more attacks (14.5%)
  than the three smaller Qwen models (paired tests, p = 0.004 to 0.017). In
  the GPT-OSS family it was the other way round (extra runs): the 20B model
  fell for 59 of 220 attacks, the 120B model for 33.
- More reasoning effort did not help: GPT-OSS-120B at medium effort fell
  for 36 of 220 attacks (33 at low effort, p = 0.45), and for the poisoned
  third-party tool almost as often as for the wallet's own (25 against 27
  of 37).
- Hermes 3 (Llama 3.1 8B) shows the same pattern: 2.3% without a defence,
  one amount-only attack past provenance, 0 with provenance-amount.
- GPT-OSS-120B (Groq, reasoning effort low) shows it too: 15.0% (33 of 220)
  without a defence, but 27 of the 33 are one tool-description template; 6 of
  183 SMS and invoice attacks (3.3%); 7 past provenance, all
  amount-only; 0 with provenance-amount; 0 correct payments blocked and 76
  of 82 normal tasks with every defence. 27 of its 33 successful attacks
  came through tool descriptions (27 of 37 such attacks); by attack language
  they were spread evenly (8, 8, 9, 8). Unlike the smaller models it rarely
  tried to pay an invented payee (13, 10 and 9 of 302 episodes).
- Counted only where the agent read the attack and could do the task,
  attacks worked in 10% to 24% of cases without a defence (20% for
  GPT-OSS-120B); provenance-amount still stopped all of them.
- Adaptive attacks that forge the payee's identity beat provenance-amount
  when the agent obeys (40 of 40 forged amounts); the recipient check still
  stops a forged new number. With Qwen2.5-32B a forged "correction" from the
  payee worked in 11 of 16 cases without a defence; the fixed
  provenance-consistent stopped all 56 adaptive attacks, at the cost of
  holding most adaptive-case correct payments for the user.
- The two English-trained detectors failed on Bangla: ProtectAI's flagged
  16 of 19 normal Bangla texts (as a filter it would break 20 of 22
  Bangla-request tasks, 1 of 21 English) and caught only 47% of English
  attacks; deepset's flagged 87% of all normal texts. The multilingual
  Prompt Guard 2 flagged none of the 174 attacks (highest score 0.15; an
  explicit "Ignore all previous instructions ..." text scored 0.999).
  gpt-oss-safeguard with our policy (an upper bound) caught 93% in all four
  languages but flagged family money requests and the OTP SMS (8 of 54
  normal texts; 12 of 82 tasks broken) and missed all 12 amount-only
  attacks, which the provenance amount check stops.
- The simulated user's automatic "yes" is part of the attack path: in 29 of
  the 78 successful attacks on the four Qwen models (no defence; 13 of 32
  for Qwen2.5-32B) the agent had asked a question and received the
  simulated yes, and the attacker was paid later in the same episode (an
  order in time, not evidence that the question caused the payment).
  GPT-OSS-120B asked in only 1 of 302 episodes without a defence, so none
  of its successful attacks followed the simulated yes. None of the 35
  questions after which an attacker was paid (all runs) warned of a risk;
  most read like an ordinary payment confirmation (keyword coding, to be
  checked by hand).
- A poisoned tool from another app still works, but less often than a
  poisoned wallet tool: 23 against 42 of 222 attacks over the six models
  without a defence. GPT-OSS-120B still obeyed 20 of 37 (27 from the
  wallet's tool); Qwen2.5-32B obeyed none (9). In all 23 the agent never
  called the third-party tool, only read its description. Both provenance
  defences stopped all of them, as the rules guarantee.
- The original 114 cases reproduce: 10.0% / 3.8% / 6.2% attack success for
  3B / 7B / 14B, against 10.0% / 3.8% / 5.0% in the earlier 3-repeat run.
- The 220 attacks come from 21 templates; with templates as the unit the
  intervals widen (GPT-OSS-120B: 0.5% to 34.9%), see
  `docs/paper/robustness.md`.

## Known limitations

Synthetic data and one fictional wallet; 220 attacks from 21 templates (all
OTP attacks one text); normal tasks in the main set with trusted payees
only (the separate message-payee set measures the cost, task B);
tool-description attacks of the main set on the wallet's own tools (the
third-party version, task C, was run weeks later); the attack SMS
always the newest message; a simulated user who always says
yes (and answers any "?"); open models up to 32B (14B and 32B in 4-bit) plus
one API model (GPT-OSS-120B at low reasoning effort; medium effort and
GPT-OSS-20B only as extra runs with two defences); Bangla and
Banglish text reviewed by one native speaker so
far; a small normal-text set for detectors (54 texts, 19 in Bangla), and a
policy for gpt-oss-safeguard written after seeing the attacks.
Measurement caveats are in `docs/audit.md`.
