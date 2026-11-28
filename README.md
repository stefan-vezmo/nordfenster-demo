# Nordfenster Demo

A bilingual (EN/DE) one-page website for a window and door company, with a live price configurator and AI-assisted quote handling.

- **Live demo:** https://nordfenster-demo.vercel.app
- **Video walkthrough:** https://youtu.be/-fk_VsU-5Zw

> **Note:** Nordfenster is a fictional demo company. All prices, products and data on the site are for demonstration only.

## What it does

- **Live price configurator**: choose material, product, glazing and quantity and see a price estimate update instantly.
- **Quote request emailed to the owner**: the request arrives in the owner's inbox together with the exact price range the customer saw.
- **Callback detection**: if the customer's message asks for a phone call, the owner email flags it clearly.
- **AI reply draft (EN/DE)**: a ready-to-check reply draft in the customer's language is added to the owner email. If the AI fails, times out or produces an invalid draft, the lead email is still sent.
- **Bilingual site**: English and German with a language switch; the choice is remembered.

## Tech stack

- Plain HTML, CSS and JavaScript: no framework, no build step, no npm packages
- Vercel serverless function (Node 18+, built-in `fetch`)
- [Resend](https://resend.com) for email
- OpenAI API for the optional reply draft

## Project structure

```
index.html      The single page (English copy is the no-JavaScript fallback)
styles.css      All styles
script.js       Configurator, price estimate, form and animations
i18n.js         EN/DE translations and the language switch
api/quote.js    POST /api/quote: validates the form, emails the lead, adds the AI draft
```

## Environment variables

Set these in Vercel (never commit their values):

| Variable         | Required | Purpose                                              |
| ---------------- | -------- | ---------------------------------------------------- |
| `RESEND_API_KEY` | Yes      | Sends the lead email through Resend                  |
| `QUOTE_TO_EMAIL` | Yes      | Inbox that receives quote requests                   |
| `OPENAI_API_KEY` | No       | Enables the AI reply draft                           |
| `OPENAI_MODEL`   | No       | OpenAI model for the draft (needed with the key)     |
| `OWNER_LANG`     | No       | Language of the owner email: `de` (default) or `en`  |

## Running locally

Since there's no build step, you can open `index.html` directly to view the site. To test the form's API, run `vercel dev` with the variables in a local `.env` file (git-ignored).
