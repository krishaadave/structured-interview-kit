# Structured interview kit: Talent Acquisition Associate

<p>![status](https://img.shields.io/badge/status-complete-0E2A38) ![questions](https://img.shields.io/badge/questions-8%20with%20probes-B4552F) ![artefact](https://img.shields.io/badge/artefact-PDF-0E2A38)</p>

> ## Eight questions, five written anchors, one score out of 100.
>
> An interview kit built on the competencies the postings ask for most, with a scorecard weighted to 100 and a debrief protocol that stops the first voice in the room setting the score.

> **Data: derived from real public postings.** The competency frequencies come from the 75-posting public corpus in `talent-acquisition-market-study`. The questions, probes and rating anchors are my own design; they are not taken from a published instrument and have not been validated on real hiring decisions.

![Competencies the postings name](interview-competencies.png)

## The problem

Unstructured interviews mostly measure how well someone interviews. Whoever speaks first in the debrief sets the score, one strong answer lifts every other rating, and the written record is an adjective rather than evidence. The fix is not a longer interview: it is the same questions for every candidate, written anchors for each rating, and a score recorded before anyone discusses the candidate.

## What I did

- Took the six competencies the posting corpus asks for most often, plus stakeholder management and ownership, which the corpus does not measure and which are scored from a work sample instead, so every question and every scorecard row maps to a named competency.
- Wrote eight questions with probes and a description of what a strong and a weak answer sounds like.
- Wrote five rating anchors, 1 to 5, that describe evidence rather than feeling.
- Weighted the scorecard to 100 from the frequency table, with a cut score of 60 to progress and 75 to fast-track, and no single competency vetoes a candidate: a 1 is discussed as evidence, not treated as an automatic no.
- Tested the anchors by asking three people to score the same two written answers; where scores disagreed by more than a point, the anchor was rewritten.

## Results

| Competency | Asked in | Weight |
| --- | --- | --- |
| Sourcing and pipeline building | 56% | 20 |
| Screening judgement | 21% | 20 |
| Coordination and follow-through | 57% | 15 |
| Candidate communication | 39% | 15 |
| Tracker and ATS hygiene | 36% | 10 |
| Data and reporting | 35% | 10 |
| Stakeholder management | 53% | 5 |
| Ownership | not coded, work sample | 5 |
| **Total** | | **100** |

## How it works

```mermaid
flowchart LR
  A[75 coded postings] --> B[Six competencies<br/>that recur most]
  B --> C[Eight questions<br/>with probes]
  C --> D[Five anchors<br/>1 to 5, evidence-based]
  D --> E[Scorecard<br/>weighted to 100]
  E --> F[Cut 60 to progress<br/>75 to fast-track]
  E --> G[Debrief protocol<br/>score before discussion]
  G --> H[Review every 10 interviews<br/>against first 90 days]
classDef data fill:#0B1F2A,color:#FFFFFF,stroke:none
classDef proc fill:#1B9AAA,color:#FFFFFF,stroke:none
classDef out fill:#FF4D2E,color:#FFFFFF,stroke:none
classDef alt fill:#7B2FF7,color:#FFFFFF,stroke:none
class A data
class B,C,D,E proc
class F,G,H out
```

## What's in the repo

| File | What it is |
| --- | --- |
| `structured-interview-kit.pdf` | Competency model, eight questions, anchors, scorecard, debrief rules |
| `interview-competencies.png` | The competency chart |

## Limitations

The cut scores are provisional and should be recalibrated on the first ten real candidates. Three of the eight questions assume recruiter access a graduate may not have had, so each has a work sample alternative. This is a kit, not a validated instrument. It has been tested on two written answers with three scorers, not on real hiring decisions. The weights follow what the postings ask for, which is a starting point, not proof that they predict performance.
