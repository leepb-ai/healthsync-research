# HealthSync Research Questionnaire

A browser-based questionnaire prototype for collecting perspectives from
clinical staff and patients about triage and hospital intake experiences.
The questions and submission flow live in `index.html` and `script.js`.

## How it works

```mermaid
flowchart LR
    Participant["Participant"]
    Form["Browser questionnaire"]
    Local["Answers saved in browser localStorage"]
    Function["Netlify sync function"]
    Airtable["Airtable Submissions table"]
    Participant --> Form --> Local
    Form -->|"Selected fields on submit"| Function
    Function -->|"Server-side token"| Airtable
```

Answers are saved in the browser while the questionnaire is in progress. On
completion, the current script sends a selected set of fields to a Netlify
Function, which forwards the payload to Airtable. The Airtable token should
remain in Netlify environment variables and must not be placed in browser code.

## Run locally

The questionnaire is a static site with a Netlify Function. To test the full
submission flow, install the Netlify CLI and run from the repository root:

```bash
netlify dev
```

Configure these environment variables in the local Netlify environment and in
the deployed site's settings:

- `BASE_ID` — Airtable base ID
- `AIRTABLE_PAT` — Airtable personal access token with only the required access

The function writes to the Airtable table named `Submissions`. The static page
can be previewed without these values, but cloud submission will fail until
they are configured.

## Deploy

Deploy the repository with Netlify. `netlify.toml` sets the publish directory
to the repository root and the functions directory to `netlify/functions`.
Set both environment variables before enabling collection.

## Data handling

This is a research prototype. Before collecting real responses, review the
questionnaire, participant notice/consent, retention policy, and access
controls with the appropriate project stakeholders. Do not collect patient
identifiers or other sensitive health information here.

## Layout

```text
index.html                 Questionnaire interface
script.js                  Question flow and submission logic
style.css                  Presentation
netlify/functions/sync.js  Server-side Airtable forwarding
netlify.toml               Netlify publish and function settings
```
