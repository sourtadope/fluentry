# Fluentry — Research Project

**Course:** 4-SRC-10-804 Scientific Research and Communication · Central Asian University
**Team:** Team 1 (CS1-23) · Team Leader: Said Tursunkulov
**Supervisor:** Dr. Eugene Castro
**Midterm panelists:** Dr. Eugene Castro, Dr. Ali Refaat Ali Moursy

📄 Full proposal: [PDF](Midterm_Proposal_Fluentry.pdf) · [DOCX](Midterm_Proposal_Fluentry.docx)

## Research topic

**Fluentry: A Telegram Mini App Platform for English Tutoring with Lesson-Anchored Spaced Repetition, Randomized Reminders and Verbatim Learner-Speech Transcription**

Independent English tutors in Uzbekistan teach through Telegram, but their tools do not connect what happens in a lesson with what the learner practises between lessons, and nothing measures whether that practice works. Fluentry already runs in production with real learners. This project turns it into a research instrument and evaluates its three core features.

## Research questions

**Main Research Question:** How can a Telegram Mini App platform for English tutoring improve learners' vocabulary retention, homework engagement and the assessment of their spoken homework?

| | Feature | Research question |
|---|---|---|
| **RQ1** | Lesson-anchored spaced repetition | To what extent does lesson-anchored spaced repetition in Fluentry improve learners' long-term recall of new English vocabulary compared with massed (non-spaced) practice of the same words? |
| **RQ2** | Randomized reminders | How do randomized Telegram bot reminders affect learners' on-time homework submission and daily vocabulary practice? |
| **RQ3** | Verbatim learner-speech transcription | How accurately can automatic speech recognition produce verbatim transcripts of English learners' spoken homework, keeping their grammatical errors, hesitations and self-corrections, and does verbatim prompting improve this accuracy? |

## Research objectives

**General objective:** to extend Fluentry, by Week 14 of the semester, into an instrumented research platform and use it to estimate (1) the retention benefit of lesson-anchored spaced repetition, (2) the effect of bot reminders on homework and practice, and (3) the faithfulness of transcripts of learner speech, while keeping the platform reliable for its everyday users.

| Objective | Target |
|---|---|
| **O1 → RQ1** | At least 12 consenting learners and 480 target words randomized 1:1 to spaced repetition or massed practice; recall test 14 days after the last practice; effect estimated with 95% CI |
| **O2 → RQ2** | At least 400 randomized reminder decisions (p = 0.5); effect on on-time submission and daily vocabulary practice estimated with 95% CI |
| **O3 → RQ3** | Annotated corpus of at least 80 learner recordings; verbatim prompting vs. no prompt (primary), newer model (secondary); targets: WER ≤ 15%, error preservation ≥ 85%, hallucinations ≤ 1% |
| **O4 → Main RQ** | API p95 latency < 300 ms; at least 200 passing automated tests; zero lost submissions; SUS usability score ≥ 70 |

## Methodology

The main question is approached as **design science**: the platform is built, deployed to real users and evaluated. Each sub-question is answered by its own quantitative study inside the running platform.

| Question | Research design | Comparison | Outcome measures |
|---|---|---|---|
| **RQ1** | Within-learner randomized experiment: each learner's new words are split 1:1 by keyed hash | Spaced repetition (days 1, 4, 11) vs. massed practice (day 11), four retrieval trials in both arms | Recall 14 days after the last practice (typing the word; choosing the meaning) |
| **RQ2** | Micro-randomized trial over six weeks | Reminder sent vs. withheld (p = 0.5) at each 24 h, 2 h and evening decision point | On-time submission; daily vocabulary practice; opt-outs |
| **RQ3** | Paired comparison of transcription conditions on the same recordings | Verbatim prompt vs. no prompt (whisper-1); gpt-4o-transcribe as secondary | WER; preservation of errors, hesitations and self-corrections; hallucination rate |
| **Main RQ** | Design science: build, deploy, evaluate | RQ1–RQ3 results together with platform quality | SUS ≥ 70; latency; lost submissions; failed deliveries |

**Analysis:** mixed-effects logistic regression with crossed random effects for learners and words (RQ1); weighted and centred least squares / GEE using the logged randomization probabilities (RQ2); Wilcoxon signed-rank tests with bootstrap 95% CI and Cohen's κ for annotator agreement (RQ3). Hypotheses and analysis code are pre-registered before data collection.

**Ethics:** informed consent with separate scopes for analytics and voice research; minors only with parental consent; pseudonymized export; in-country data storage under Law ZRU-547; reminders are withheld, never homework.

<p><img src="architecture.png" width="720" alt="System architecture"></p>
<p><img src="research-data-flow.png" width="720" alt="How normal use of Fluentry produces the data for RQ1–RQ3"></p>

## Built this semester

- Append-only learning-event log (`word_reviews`) so retention can be measured
- Experiment allocator for word-level and reminder-level randomization
- ASR evaluation harness (WER, error preservation, hallucination check)
- Teacher analytics dashboard and pseudonymized export
- Consent screens, encrypted backups, CI pipeline

## Timeline

| Weeks | Milestone |
|---|---|
| 1–3 | Audit of v8.49, literature review, architecture and ERD, **midterm proposal** ✅ |
| 4–6 | Data localization, encrypted backups, review log, consent screens, RQ1 allocator, pre-registration |
| 7–8 | RQ2 reminder randomization, ASR harness, recruitment of learners and pilot teachers |
| 9–10 | Teacher dashboard, export, corpus annotation |
| 11–12 | Delayed tests, end of data collection, ASR runs, testing, SUS survey |
| 13 | Analysis of RQ1–RQ3 |
| 14 | Final report, documentation, final presentation |

## References

The full IEEE reference list (42 sources) is at the end of the [proposal](Midterm_Proposal_Fluentry.pdf). Key sources: Cepeda et al. (2006) and Kim & Webb (2022) on spacing; Karpicke & Roediger (2008) on retrieval practice; Settles & Meeder (2016) on spaced-repetition models; Klasnja et al. (2015) on micro-randomized trials; Radford et al. (2023) and Koenecke et al. (2024) on Whisper.
