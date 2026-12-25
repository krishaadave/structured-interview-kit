# Structured interview kit: Talent Acquisition Associate

An interview kit that scores candidates on what the job actually asks for: six competencies drawn from 75 live postings, eight questions with probes, anchored rating scales, one weighted scorecard and a debrief protocol.

**In this repository**
- `structured-interview-kit.pdf` — the competency model, the eight questions with probes and strong and weak answers, the rating anchors, the scorecard and the debrief rules

## The problem

Unstructured interviews mostly measure how well someone interviews. Whoever speaks first in the debrief sets the score, one strong answer lifts every other rating, and the written record is an adjective rather than evidence. The fix is not a longer interview. It is the same questions for every candidate, written anchors for each rating, and a score recorded before anyone discusses the candidate.

## What I did

- Took the six competencies the posting corpus asks for most often, so the interview tests what the job advertises rather than what the interviewer enjoys asking about.
- Wrote eight questions, one or more per competency, each with probes and a description of what a strong answer and a weak answer look like.
- Wrote five rating anchors, 1 to 5, that describe evidence rather than feeling: a 5 gave a specific example with numbers and named the trade-off, a 3 has the right method on a thin example, a 1 has no example or one that shows the opposite.
- Weighted the scorecard to 100 from the frequency table, set a cut score of 60 to progress and 75 to fast-track, and made any competency scored 1 a no regardless of the total.
- Tested the anchors by asking three people to score the same two written answers. Where their scores disagreed by more than one point, the anchor was rewritten rather than the answer.

## The competency model

| Competency | Asked in | What it means on the job |
| --- | --- | --- |
| Sourcing and pipeline building | 56% | Finds candidates through the channels the posting names, and keeps a pool for the next role |
| Screening judgement | 21% | Reads a CV against a JD and can say, line by line, why it passed or failed |
| Coordination and follow-through | 57% | Runs the calendar, the panel and the follow-up without dropping anyone |
| Candidate communication | 39% | Every candidate hears back; the promise in the posting is the promise kept |
| Tracker and ATS hygiene | 36% | Every stage recorded the same day, in a form the next person can read |
| Data and reporting | 71% | Builds and reads the weekly pipeline view: where candidates stall, and why |

## The scorecard

Sourcing and pipeline building 20, screening judgement 20, coordination and follow-through 15, candidate communication 15, tracker and ATS hygiene 10, data and reporting 10, stakeholder management 5, ownership 5. Weighted score is the 1 to 5 rating divided by five and multiplied by the weight, so the total lands out of 100. Cut score 60, fast-track 75.

## The debrief rules

Every interviewer scores alone, in writing, before anyone speaks. Discussion is about evidence, not adjectives. A score changes only on new evidence, and the new evidence gets written down. Every candidate gets a decision within five working days of their last round and a sentence of feedback if they ask. Once every ten interviews, compare scores against the first 90 days of the people hired: if the scorecard cannot tell a good hire from a weak one, the scorecard is wrong, not the hires.

## How this was built

The competency model comes from coding 75 live talent acquisition postings against a 50-term dictionary; that study and its dataset are in a separate repository, `talent-acquisition-market-study`. The weights follow the frequency table, rounded to a total of 100. The questions and anchors were written against the competencies and then tested on written answers.

## Limitations

This is a kit, not a validated instrument. It has been tested on two written answers with three scorers, not on real hiring decisions. The weights follow what the postings ask for, which is a starting point, not proof that they predict performance.
