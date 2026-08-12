# Nexa AI — Website Auditor

> Audit your website. Boost performance.

Nexa is an AI-powered website auditing tool that analyzes a website's performance, SEO, accessibility, and best practices, then turns the audit results into clear, actionable AI recommendations.

🌐 Live Demo: https://globalsufyanenterprise.github.io/nexa-ai-website-auditor/

---

## 📸 Screenshots

### Homepage

Nexa provides a simple interface where users can enter a website URL and start an audit.

![Nexa AI Homepage](assets/nexa-home.png)

### Website Checks & AI Insights

Nexa presents website health information across multiple categories and provides AI-powered recommendations for improvement.

![Nexa AI Features and Insights](assets/nexa-insights.png)

---

## 🚀 Features

- 🌐 Website URL auditing
- ⚡ Performance analysis
- 🔍 SEO analysis
- ♿ Accessibility analysis
- 🛠️ Best-practice checks
- 📊 Website audit scores
- 🤖 AI-powered recommendations
- 💡 Explanations of detected issues
- 🔧 Suggested ways to fix problems
- 📱 Responsive interface
- 🔐 Server-side API handling

---

## 🧠 How Nexa Works

The audit process follows a simple pipeline:

```text
User enters website URL
          ↓
       Nexa UI
          ↓
Supabase Edge Function
          ↓
Google PageSpeed Insights
          ↓
   Real audit results
          ↓
Supabase Edge Function
          ↓
     Google Gemini
          ↓
AI-generated recommendations
          ↓
       Nexa UI
