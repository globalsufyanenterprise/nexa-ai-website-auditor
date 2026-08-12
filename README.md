# Nexa AI — Website Auditor

Nexa is an AI-powered website auditing project that turns real website audit data into a simple, actionable improvement plan.

## What it does

1. The user enters a website URL.
2. Nexa sends the URL to a Supabase Edge Function.
3. The audit service obtains website performance/SEO/accessibility/best-practice data.
4. The audit results are displayed in the Nexa interface.
5. The real audit scores and issues are sent to a second Supabase Edge Function.
6. Google Gemini interprets those findings and generates structured recommendations.
7. Nexa displays the AI Improvement Plan.

## Tech stack

- **HTML5** — page structure
- **CSS3** — UI, responsive layout and animations
- **JavaScript** — frontend logic, API requests and dynamic rendering
- **TypeScript** — Supabase Edge Function backend
- **Supabase Edge Functions** — server-side API layer
- **Google PageSpeed Insights** — website audit data
- **Google Gemini API** — AI explanations and recommendations
- **Fetch API / JSON** — communication between the frontend and backend

## Architecture

```text
User
  ↓
Nexa frontend (HTML + CSS + JavaScript)
  ↓
Supabase Edge Function: audit-website-v2
  ↓
Website audit / PageSpeed data
  ↓
Supabase Edge Function: ai-recommendations
  ↓
Google Gemini
  ↓
Structured AI improvement plan
  ↓
Nexa UI
```

## Security

Gemini credentials must remain server-side in Supabase Edge Function secrets. Do not commit API keys, `.env` files containing secrets, or service-role credentials to GitHub.

Expected Supabase secret:

```text
GEMINI_API_KEY
```

## Run locally

This project is a static frontend. For a quick local preview, serve the repository with any static HTTP server, for example:

```bash
python -m http.server 8000
```

Then open `http://localhost:8000`.

The frontend is already configured to call the project's deployed Supabase Edge Functions.

## Project goal

The goal of Nexa is not only to show website scores, but to explain why a site received those results and provide practical next steps in plain language.

## Future ideas

- User accounts and saved audit history
- Before/after audit comparison
- Scheduled website monitoring
- Downloadable reports
- Notifications when scores change

## Author

**Mohammad Sufyan** — Developer & Builder of Nexa
