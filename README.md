# Jev builds

Decision model builds by engineers who build with [Eventum](https://www.eventum.ai). Each one puts Jev, the System One model made by [TypeSafe](https://typesafe.ai), on one real decision and measures it against another way of doing the same job.

Decision models, which TypeSafe calls System One models, answer one narrow question with a typed answer and a probability, and write no text. Jev makes the judgments and code makes the decision. TypeSafe explains its name for the class in [Don't Call It a Decision Model](https://typesafe.ai/blog/dont-call-it-a-decision-model).

Eventum is a TypeSafe implementation partner and has run Jev in its own systems since before its public launch.

This repository is an index of the [Jev build log](https://www.eventum.ai/jev-builds) on Eventum's site. Where a build's code is published, it lives in the builder's own repository, under the builder's name and license.

## The builds

In the order of the build log. Every figure is the builder's own measurement.

### Jev walks a PDF's table of contents to find the answer

A search that treats a long PDF's own table of contents as a tree. Jev ranks the sections, checks the pages in the most promising one, and stops when it judges that nothing the question needs is missing.

- **What Jev judges:** which section is most likely to hold the answer, whether a page states evidence the question needs, and whether anything is still missing. Python code walks the contents and decides when to stop.
- **Result:** returned pages that support the correct answer in 59 of 60 runs, at about 13x lower cost and 2.6x the speed of OpenAI's gpt-6.1-sol walking the same contents. Jev checking every page and the OpenAI model both scored 60 of 60.
- **Tested:** Jev 1.13.0, 10 November 2026, 20 questions over 4 PDFs, 3 runs each.
- **Built by:** [Gassyr Bakubay](https://www.eventum.ai/jev-builds/pdf-table-of-contents-search)
- **Code:** [bakubay/jev-dfs-document-search](https://github.com/bakubay/jev-dfs-document-search) (Apache 2.0)
- **Write-up:** [the build page](https://www.eventum.ai/jev-builds/pdf-table-of-contents-search), with the comparison, the limits and a 28-second video

### Jev decides which contract clauses an expensive model never has to read

Jev reads every clause of 53 license agreements against six rules. A clause it rejects on all six is skipped and never reaches the expensive model. The loss is counted against the provisions lawyers marked in CUAD.

- **What Jev judges:** six yes-or-no questions per clause, one per rule, in a single request. Code skips a clause only when all six probabilities are below the cutoff.
- **Result:** with the cutoff aimed at losing 1% of marked provisions, 31.5% of clauses skipped and 4 of 378 provisions lost (1.1%). The expensive model was not run, so the saving is an estimate. Depending on which half of the documents set the cutoff, the skipped share moved from 14.6% to 51.0%.
- **Tested:** Jev 1.14.0, 13 November 2026, 53 agreements, 3,246 clauses.
- **Built by:** [Mukammed Alimbet](https://www.eventum.ai/jev-builds/contract-clause-filter)
- **Code:** [MuhammedTech/clause-classification-with-jev](https://github.com/MuhammedTech/clause-classification-with-jev) (MIT), with [the operating point tables](https://github.com/MuhammedTech/clause-classification-with-jev/blob/main/docs/operating-point.md)
- **Write-up:** [the build page](https://www.eventum.ai/jev-builds/contract-clause-filter), with the method and the limits

### Jev sorts payment fraud alerts into five types, against GPT-4o-mini

Each simulated alert carries one transaction and 19 signals. Jev names the type of fraud and says whether to hold the payment.

- **What Jev judges:** which of five alert types this is, and whether the payment should be held, in one request. Code settles an alert only when the probability of the chosen type is 0.85 or more.
- **Result:** macro F1 of 0.891, against 0.474 and 0.577 for GPT-4o-mini (answering directly, reasoning first). An analyst's rules scored 0.831 and a model trained on 10,000 alerts 0.960.
- **Tested:** Jev 1.14.0, 8 November 2026, 500 simulated test alerts.
- **Built by:** [Anuar Sultan](https://www.eventum.ai/jev-builds/fraud-alert-triage)
- **Code:** [cpipi/fraud-triage-jev](https://github.com/cpipi/fraud-triage-jev) (MIT)
- **Write-up:** [the build page](https://www.eventum.ai/jev-builds/fraud-alert-triage), with the method and the limits

### Jev beside chat models in an open-source signal benchmark

An open-source server turns market data into a fixed set of options and asks models to choose. Version 2 adds Jev beside chat models. A benchmark, not trading advice.

- **What Jev judges:** which of the offered target levels to pick, and in backtests the probability that the pick reaches its success condition. Code maps the pick to a direction and applies a fixed stop rule.
- **Result:** 2.21 s per call against 12.35 s for GPT-6 Luna, with the same direction on 96.9% of repeat calls against 62.9%. Its calibration was no better (Brier score 0.263 against 0.214).
- **Tested:** Jev 1.14, server version 2 released 8 November 2026, 35 test windows of BTCUSDT one-hour candles fetched from Binance, 22 October to 7 November 2026 (UTC).
- **Built by:** Haidar Ali
- **Code:** [haidarali0/Trading-Signal-Server](https://github.com/haidarali0/Trading-Signal-Server/tree/v2) (MIT)
- **Write-up:** [the build page](https://www.eventum.ai/jev-builds/trading-signal-benchmark), with the method and the limits

### Jev decides whether an edited document still supports a stored fact

A memory system stores facts taken from documents. When a document changes, a judge checks whether the new text still supports each fact. Jev was measured alone and as a first pass in front of an LLM judge.

- **What Jev judges:** one question per case with four verdicts: supported, contradicted, unmentioned or cannot tell. Code lets the verdict stand at a confidence of 0.85 or more and sends the rest to the LLM judge.
- **Result:** Jev decided 37% of cases alone and was right on 91% of them. In front of GPT-6.1 Terra or Claude Sonnet 5.5 that cut cost by 29 to 31% with accuracy within 1 case of 172. In front of GPT-6 Luna the cost was 20% higher.
- **Tested:** Jev 1.14, 5 and 6 November 2026, 172 hand-labeled cases.
- **Built by:** [Iurii Dremov](https://www.eventum.ai/jev-builds/knowledge-drift-judge)
- **Report:** [JEV-DRIFT-CASCADE.md](knowledge-drift-judge/JEV-DRIFT-CASCADE.md), the builder's full report, with [his chart](knowledge-drift-judge/jev-threshold-sweep.png), published here with his permission
- **Code:** not published. The builder's code and test cases are private.
- **Write-up:** [the build page](https://www.eventum.ai/jev-builds/knowledge-drift-judge), with the method and the limits

### Labeling remote jobs: Jev against Claude Haiku 5.5

RVC, a job board for remote work, labels each new posting as worldwide remote, remote in one country, hybrid or on-site. Jev was tested on that label against Claude Haiku 5.5, RVC's production model at the time of the test.

- **What Jev judges:** one question per posting, with five options whose definitions carry RVC's rules for the edge cases. One call per posting.
- **Result:** 97.1% accuracy for Jev 1.14 against 94.5% for Claude Haiku 5.5 with reasoning, which the builder calls a tie, with Jev about 50 times faster (0.18 s against 9.0 s per posting) and about 6 times cheaper ($0.23 against $1.32 per 1,000 postings). With generic option definitions Jev scored 88.6%.
- **Tested:** Jev 1.14, October 2026, 200 postings drawn from 24,346, with the plan, sample and scoring fixed and timestamped before the run.
- **Built by:** [Dmitry Ivanov](https://www.eventum.ai/jev-builds/remote-job-labels)
- **Data and scoring:** [maketeamake/rvc-work-arrangement-benchmark](https://github.com/maketeamake/rvc-work-arrangement-benchmark) (MIT code, CC BY 4.0 data). The prompts and question sets are not published.
- **Write-up:** [the build page](https://www.eventum.ai/jev-builds/remote-job-labels), with the method and the limits
- **Article:** [How we got a cheap classifier to label remote jobs as well as Haiku 5.5](https://www.eventum.ai/blog/how-we-got-a-cheap-classifier-to-label-remote-jobs-as-well-as-haiku), the builder's own write-up on Eventum's blog

### Jev routes each message in a booking assistant, against two Gemini models

An assistant for finding accommodation first decides what each message is: a new search, a change to the search, a question about a listing, or general chat. Jev was tested as an alternative to the assistant's Gemini router, against Gemini 2.5 Flash and Gemini 3.5 Flash-Lite.

- **What Jev judges:** one API request per message with one to five choice questions, depending on the conversation state, each answered independently. Deterministic code combines the answers into a route, and returns "incomplete" instead of a route when they contradict each other.
- **Result:** 77 of 81 held-out cases routed to the right action, the same as Gemini 2.5 Flash (Gemini 3.5 Flash-Lite: 76), with 1 critical error against 2 and 5. Median routing latency 0.467 s against 2.168 s and 1.432 s. Estimated cost per 1,000 requests $0.09 against $1.06 and $1.37 with the prompt caching seen in the runs ($1.76 and $1.41 with none).
- **Tested:** Jev 1.14.0, November 12, 2026, 81 held-out cases and 58 development cases, 112 of the 139 based on Taskmaster-2.
- **Built by:** [Leyla Mehtiyeva](https://www.eventum.ai/jev-builds/booking-assistant-routing)
- **Benchmark:** [leylamehtiyeva/booking-ai-router-benchmark](https://github.com/leylamehtiyeva/booking-ai-router-benchmark) (MIT code, CC BY 4.0 cases), with the labeled cases, saved predictions and the scoring code to recompute the results offline. The assistant's own code is not published.
- **Write-up:** [the build page](https://www.eventum.ai/jev-builds/booking-assistant-routing), with the method, the limits, the architecture and a demo recording

### Jev answers rubric questions first, and a person takes the ones it is unsure of

Teams that check LLM-written texts with yes/no rubric questions pay a person for every answer. Jev answered first, with a probability, and a person answered the questions it was unsure of. Measured on InFoBench questions, each answered by three experts, against gpt-6-luna in the same role.

- **What Jev judges:** one request per LLM-written text, with the probability that each of its rubric questions is answered yes. Code takes "yes" above an upper boundary and "no" below a lower one, and sends the questions in between to a person.
- **Result:** in the test planned in advance, the answers taken from Jev were right 93.0% of the time, 1.1 points short of the 94.1% bar the builder set. In a later check, made after that result, a person answered 25 of every 100 questions and the combined answers were right 94.9% of the time, against 93.3% for the person alone. Jev answered all 1,115 questions for about 1.6 cents in 8 seconds, against $0.064 and 115 seconds for gpt-6-luna.
- **Tested:** jev-1.14.0, November 2026, repeated 4 December 2026, 1,115 questions from 50 tasks.
- **Built by:** [George Atoyan](https://www.eventum.ai/jev-builds/rubric-judge)
- **Code:** [atoyangeor/jev-rubric-judge](https://github.com/atoyangeor/jev-rubric-judge) (MIT)
- **Write-up:** [the build page](https://www.eventum.ai/jev-builds/rubric-judge), with the method and the limits

### Jev scores each coding task, and code picks which Claude model gets it

An AI coding agent hands each task to a model. Jev scored four coding tickets on seven questions, and fixed rules in code picked the Claude model. Measured against sending every ticket to the top model, Claude Fable 5.1, and against a fresh Claude Fable 5.1 reading each ticket and choosing. A small test, not a production benchmark.

- **What Jev judges:** one request per ticket, scoring it from 0 to 3 on scope, reasoning, ambiguity, risk, independence, parallelism and verifiability. Code adds reasoning, ambiguity and risk into a difficulty that picks Haiku, Sonnet, Opus or Fable, with risk setting a floor. When Jev is unsure of a score, a read-only agent on Haiku looks at the code and Jev scores the ticket again.
- **Result:** all three setups passed the same 51 hidden tests. The models cost $3.47 with Jev choosing, $6.37 with Claude Fable 5.1 choosing and $9.09 with Claude Fable 5.1 on every ticket. Jev's six calls that chose the models cost $0.0005, against $1.69 for the Claude calls that did the same job.
- **Tested:** jev-latest, September 19 and 20, 2026, four tickets for a 139-line Python app, one run per setup.
- **Built by:** [Zaid Marji](https://www.eventum.ai/jev-builds/coding-model-router)
- **Code:** [LoomLabs-Venture-Studio/model-router](https://github.com/LoomLabs-Venture-Studio/model-router) (MIT)
- **Write-up:** [the build page](https://www.eventum.ai/jev-builds/coding-model-router), with the method, the limits and three animated figures

### Jev marks Medicaid caseworker tasks urgent, priority or routine, against GPT-4o-mini

A caseworker queue needs each pending Medicaid task marked urgent, priority or routine under a written rubric, with unclear cases sent to a person. Jev and GPT-4o-mini got the same case note, the same facts pulled out by code and the same rubric.

- **What Jev judges:** three choice questions in one request: the priority, the rubric rule behind it, and whether a person should look. Code settles a case only when Jev's confidence in the priority is at least 0.85, the review answer is none and the rule fits the priority. Everything else goes to a caseworker.
- **Result:** Jev matched the reference priority on 73.0% of 200 held-out synthetic cases, against 57.5% for GPT-4o-mini. Of the 29 cases Jev settled without review, 28 matched (GPT-4o-mini: 45 of 74). Jev marked 44 of the 67 urgent cases urgent, against 57 for GPT-4o-mini, and took a median 253 ms per case against 2,035 ms. After the builder fixed the deadline extractor, a re-run on the same cases, no longer held out, gave 89.0% against 68.0%. The program that wrote the cases also set their reference priorities, so the figures measure agreement with the rubric's rules, not with caseworkers.
- **Tested:** jev-1.14.0, November 23, 2026, 200 synthetic Maryland cases scored with the pipeline frozen beforehand.
- **Built by:** [Brahma Sen](https://www.eventum.ai/jev-builds/medicaid-caseworker-triage)
- **Code:** [brahmapsen/jev-medicaid](https://github.com/brahmapsen/jev-medicaid) (MIT), with [the rubric](https://github.com/brahmapsen/jev-medicaid/blob/main/benchmark/stage1e/v1.0.0/frozen/rubric.md)
- **Write-up:** [the build page](https://www.eventum.ai/jev-builds/medicaid-caseworker-triage), with the method and the limits

### Jevoodle: Jev recognizes a drawing while you draw

Entry 011. Eventum’s drawing game needs to recognize unfinished sketches and can look again 350 ms after each answer. Jev, TypeSafe’s System One model, was paired with GPT-5.4 mini on the same images and 50 playable words.

- **What Jev judges:** which word best matches a 280 × 280 image of the strokes so far. Game code ranks the playable words. The player wins when their word leads on two looks in a row, subject to checks for writing and unsafe content.
- **Result:** finished accuracy 404 of 500 (80.8%) against 337 of 500 (67.4%) for GPT-5.4 mini; at 60% drawn, 195 of 500 (39.0%) against 141 of 500 (28.2%). Median request time 117 ms against 874 ms, with a 90th-percentile time per Jev look of 183 ms against 1,214 ms for GPT-5.4 mini. Jev had 0 failed requests; GPT-5.4 mini had 6. Failed requests count as wrong. No successful answer was retried.
- **Cost:** returned usage totals $0.04905 for Jev and $0.41374 for GPT-5.4 mini, across all 1,000 looks per model. 6 OpenAI requests returned no usage, so their charges remain unknown. Token-based estimates at list prices, not invoices.
- **Tested:** jev-1.14.0 and gpt-5.4-mini-2026-03-17, December 17, 2026. 500 saved Quick, Draw! sketches, 10 for each of the 50 playable words, at 60% of pen points and finished. Up to four concurrent requests per model in paired waves from one PC. Jev retains the production safety checks; GPT-5.4 mini only picks a word from the 50-word list. This does not measure live player latency.
- **Built by:** [David Bressler](https://www.eventum.ai/jev-builds/jevoodle)
- **Code:** [EventumAI/jevoodle](https://github.com/EventumAI/jevoodle) (MIT code; Quick, Draw! sketches under CC BY 4.0)
- **Game:** [Jevoodle](https://www.jevoodle.com), with [the explainer](https://www.jevoodle.com/jev)
- **Write-up:** [the build page](https://www.eventum.ai/jev-builds/jevoodle), with the paired comparison, the limits and the launch film

### Jev reranks hybrid search results, against a cross-encoder reranker

Hybrid search, keyword and vector search fused into one list, finds 30 candidate passages for each question, and a reranker puts them in order. Jev was tested as the reranker on FiQA, a public set of financial questions with recorded answers, against an INT8 MiniLM cross-encoder ordering the same 30 passages.

- **What Jev judges:** one request per question with 30 yes-or-no questions, one per passage: does this passage help answer the question, even partially? Code sorts the passages by Jev's probability of yes, highest first.
- **Result:** 0.4802 nDCG@10 (how high the recorded answers sit in the top ten, from 0 to 1), against 0.3777 for the cross-encoder and 0.3414 for hybrid search alone. The paired 95% interval for Jev's lead over the cross-encoder is +0.0830 to +0.1216. Dropping passages below 0.40 cut the lists by 51.4% and scored 0.4760. The cross-encoder reads at most 512 tokens and cut 1,199 of the 19,440 question and passage pairs, while Jev read every passage in full.
- **Cost:** about $0.17 per 1,000 questions for Jev at its launch price, which runs to December 31, 2026, and $0.35 at the standard price. The cross-encoder ran locally, with no API fee.
- **Tested:** jev-1.16.0, December 17, 2026, 648 held-out questions, with the wording and the cutoff chosen on 500 separate development questions and frozen first.
- **Built by:** [Konstantin Kotik](https://www.eventum.ai/jev-builds/hybrid-search-reranking)
- **Code:** [kotikkonstantin/jev-hybrid-search-benchmark](https://github.com/kotikkonstantin/jev-hybrid-search-benchmark) (MIT code, CC BY-SA 4.0 data), with [an example that runs without an API key](https://github.com/kotikkonstantin/jev-hybrid-search-benchmark/tree/main/contribution/cookbooks/fiqa_hybrid)
- **Write-up:** [the build page](https://www.eventum.ai/jev-builds/hybrid-search-reranking), with the method and the limits

## Eventum's own work with Jev

- [How Eventum cut LLM screening costs 104x with TypeSafe](https://www.eventum.ai/case-studies/how-eventum-cut-llm-screening-costs-104x-with-typesafe) (case study)
- [In-context learning at scale: what Jev changes](https://www.eventum.ai/blog/in-context-learning-at-scale-what-jev-changes) (article)

## Have a decision like one of these?

Eventum is an AI engineering consultancy that builds production AI systems. Putting decision models into production is part of that work. [Book a call](https://www.eventum.ai/book-a-call).
