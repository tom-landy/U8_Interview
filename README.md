# Unit 8 catch-up interview

A single page for BTEC Level 3 Business Unit 8 learners who missed the live selection interviews. The learner does both roles the spec requires for B.P4, then the teacher generates and signs an observation record.

## What the learner does

1. **Details and job packs.** Part 1 pack is the job they apply for (ideally a classmate's B.P3 pack, samples provided). Part 2 pack is their own B.P3 job description, person spec and interview questions.
2. **Candidate.** An AI panel runs a 6-question interview with follow-ups on vague answers, then takes the learner's questions.
3. **Review.** An AI applicant's application appears. The learner writes shortlisting notes.
4. **Interviewer.** The learner interviews the applicant. The applicant has hidden weak spots that only come out with probing follow-ups, so B.M2 questioning is visible in the transcript.
5. **Decide.** Scores against their own criteria, decision, justification, equal opportunities note.
6. **Reflect.** Three short answers that feed C.P5 and C.P6.
7. **Teacher sign-off.** Teacher code unlocks an AI-drafted record: B.P4 and B.M2 judgements with quoted evidence, witness statement, SWOT starting points, activity log, full timestamped transcripts. Teacher edits, sets their own judgements, prints or saves as PDF.

Authenticity: paste and drag-drop are blocked in answer boxes and logged, leaving the page is logged with time away, each turn records voice or typed, keystrokes and time taken. Progress is saved in the browser, so a refresh or crash does not lose work. Nothing is stored on the server.

## Deploy on Render

1. Push this repo to GitHub.
2. Render dashboard: **New > Blueprint**, pick the repo. It reads `render.yaml`.
3. Fill in the three secret values when prompted:
   - `ANTHROPIC_API_KEY`: from console.anthropic.com
   - `ACCESS_CODE`: the session code you give learners
   - `TEACHER_CODE`: your code for the sign-off step
4. `CLAUDE_MODEL` defaults to `claude-opus-5-5`.

The blueprint uses the free plan, which sleeps after 15 minutes idle and takes about a minute to wake. Open the page yourself before the lesson, or switch `plan` to `starter`.

## Run locally

```bash
npm install
```

```bash
ANTHROPIC_API_KEY=sk-ant-... ACCESS_CODE=demo TEACHER_CODE=teach npm start
```

Then open http://localhost:3000.
