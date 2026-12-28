# AI Resume + Job Matcher

<!-- live-demo:start -->
[![Live Demo](https://img.shields.io/badge/LIVE_DEMO-Open_App-087F6D?style=for-the-badge)](https://resume-insight-ai.netlify.app/)

🌐 **Live App:** [https://resume-insight-ai.netlify.app/](https://resume-insight-ai.netlify.app/)

<!-- live-demo:end -->


[![GitHub repository](https://img.shields.io/static/v1?label=GitHub&message=kalyan870%2FAI-Resume-Job-Matcher-System&color=181717&style=flat-square&logo=github)](https://github.com/kalyan870/AI-Resume-Job-Matcher-System) [![Primary language](https://img.shields.io/badge/Primary%20language-HTML-2563eb?style=flat-square)](https://github.com/kalyan870/AI-Resume-Job-Matcher-System) [![Hosted preview](https://img.shields.io/badge/Hosted%20preview-Open-2ea44f?style=flat-square)](https://resume-insight-ai.netlify.app/)

<p align="center"><strong>A single-page, browser-only prototype that compares resume text with a sample job description and highlights matching skill keywords.</strong></p>
**Live link:** [https://resume-insight-ai.netlify.app/](https://resume-insight-ai.netlify.app/)

<p align="center">HTML · CSS · JavaScript · Local heuristic analysis</p>

## Live preview

![Live screenshot of AI Resume + Job Matcher](docs/screenshots/live-preview.png)

[Open the live app →](https://resume-insight-ai.netlify.app/)

## Sample match preview

This capture uses fictional resume text and one of the bundled sample roles. The keyword-overlap score is illustrative and is not a hiring recommendation.

![Resume matcher sample result with matched and missing keyword categories](docs/screenshots/resume-job-match-sample.webp)

## Project overview

Paste resume text or select a text-based file, choose one of ten bundled sample jobs, or paste a custom job description. The page calculates a keyword-overlap score, groups matched and missing terms into skill categories, and displays a results breakdown.

## Architecture

![AI-Resume-Job-Matcher-System architecture map](docs/images/ai-resume-job-matcher-system-architecture.png)

[Architecture notes](docs/architecture.md) · [Editable SVG](docs/images/ai-resume-job-matcher-system-architecture.svg)


```mermaid
flowchart LR
  U[User] --> P[Single-page HTML interface]
  P --> T[Resume text and job description]
  T --> H[In-browser keyword matching]
  H --> R[Score, matched skills, missing skills]
  R --> P
```

No server, AI model, database, or external resume parser is included. Sample jobs and scoring keywords are bundled in the page. Results are illustrative and should not be treated as hiring decisions or a validated ATS score.

## Run locally

Open [`index (1).html`](index%20%281%29.html) in a modern browser. No install or build step is required. For a local web server, serve the repository directory with any static-file server.

## Use it

1. Paste resume text, or try a text-based file and review the extracted text.
2. Select a sample role or paste a job description.
3. Choose **Analyze Match** and review the score and skill categories.
4. Edit the inputs to compare a different role.

PDF/DOCX parsing is not implemented; the upload logic reads text and should not be relied on to extract formatted documents accurately. The browser performs the analysis locally in the page.

## Project structure

- `index (1).html` — page markup, styles, sample jobs, and matching logic
- `LICENSE` — repository license
