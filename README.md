# CheckMate

CheckMate is a fact-checking web app for news content. Paste a link to a news video, an article or a social post, and CheckMate:

1. **Extracts the content** – transcribes video/audio or reads the text of an article or post.
2. **Detects claims** – marks sentences that are factual claims, forecasts or opinions.
3. **Checks claims against sources** – official data, experts and independent reports, with a link to every source.
4. **Builds a citation tree** – shows which source quoted which, and how faithful each one stayed to the original statement (e.g. a dropped condition, a number that grew, a quote taken out of context).

CheckMate does not hand down verdicts. It shows the full picture so readers can decide for themselves.

> Year-long university project. The VISION video and mockups use a fictional example.

## Main flow

| Step | Screen | What happens |
|------|--------|--------------|
| 1 | Home | Paste a link (video, article, post, file or pasted text) |
| 2 | Processing | Download → extract text / transcribe → detect claims → search sources → build citation tree |
| 3 | Claims | Every claim with a label: supported, inaccurate, disputed, forecast, opinion |
| 4 | Claim check | Sources that support or dispute the claim, with source type and independence |
| 5 | Source tree | Who quoted whom, and a "faithfulness to the original" score per source |

## Repository structure

```
docs/            Project documents (vision, architecture, decisions)
  vision/        VISION materials
frontend/        Web client
backend/         API server
pipeline/        Processing pipeline
  ingestion/       Fetch videos, articles and posts
  transcription/   Speech-to-text for video and audio
  claims/          Claim detection and classification
  sources/         Source search and claim checking
  citation_tree/   Citation graph and faithfulness scoring
tests/           Automated tests
```

## Project management

Work is tracked in Jira: [Project CheckMate](https://leonidltalis.atlassian.net/jira/software/projects/SCRUM) (key `SCRUM`).

- **Epics** group the work by product area; **user stories** (`US-01` … `US-18`, label `user-story`) carry acceptance criteria that feed the test plan.
- Team meetings, decisions and rejected ideas are logged as issues with the labels `meeting`, `decision` and `rejected-idea`.

 Reference the issue key in branch names and commit messages, for example:

```
git checkout -b SCRUM-12-claim-detection
git commit -m "SCRUM-12 Add claim detection baseline"
```

## Team

- Leonid Talis
- Matviy Terekhov
