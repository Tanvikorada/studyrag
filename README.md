# StudyRAG — AI Study Assistant

A RAG-powered study assistant that answers questions from **your own notes**. Upload PDFs, paste text, or photograph handwritten pages — then ask anything, generate exam questions, summarize topics, and compare concepts. Built for SRMIST students.

---

## How it works

Every time you ask a question, the app feeds your actual notes into Claude before generating an answer. The AI doesn't guess from the internet — it reads your material and answers from that. That's RAG (Retrieval-Augmented Generation).

---

## Features

- **Ask your notes** — chat with your uploaded material in plain English
- **Exam question generator** — MCQ, short answer, long answer, true/false, pick difficulty
- **Topic summarizer** — concise, detailed, bullet points, or ELI5 style
- **Compare two topics** — side-by-side with definitions, key points, similarities, differences
- **PDF upload** — text extracted automatically
- **Image upload** — AI reads handwritten notes via Claude Vision
- **Paste text notes** — add typed notes with title and subject

---

## Access modes

When someone opens the app they see two options:

**Use shared key (PIN)**
- Enter the PIN to use the owner's API key
- Limited to 5 free AI queries per device per day
- Limit resets at midnight
- No signup needed

**Use my own key**
- Paste a personal Anthropic API key
- Completely unlimited queries
- Key saved in browser — no need to re-enter next time
- Free keys available at console.anthropic.com

---

## Setup before deploying

Open `studyrag-share.html` and find the config block near the top of the script (around line 3). Fill in your details:

```js
const OWNER_KEY   = 'YOUR_ANTHROPIC_API_KEY_HERE';  // your sk-ant-... key
const ACCESS_PIN  = '9606';                          // PIN your friends enter
const DAILY_LIMIT = 5;                               // free queries per device/day
```

Replace `YOUR_ANTHROPIC_API_KEY_HERE` with your actual key from Anthropic. The PIN and daily limit are already set — change them if you want.

---

## Deploying

**Option A — Netlify Drop (30 seconds, no account needed)**
1. Go to [app.netlify.com/drop](https://app.netlify.com/drop)
2. Drag and drop `studyrag-share.html`
3. You get a live URL instantly (e.g. `https://random-name.netlify.app`)
4. Share that link with your friends

**Option B — GitHub Pages (permanent URL)**
1. Create a new repo on GitHub
2. Upload `studyrag-share.html` renamed to `index.html`
3. Go to Settings → Pages → Source: main branch → Save
4. Live at `https://yourusername.github.io/repo-name`

**Option C — Local use**
Just open the file directly in Chrome or Edge. Everything works without a server.

---

## Sharing with friends

Once deployed, share the link and the PIN privately. Keep the PIN between your friend group — if random people find the link and know the PIN, they'll use your API credits.

The 5 queries/day limit per device means even if 10 friends use it, you'll spend at most 50 queries a day. Claude Haiku (the model used) costs roughly $0.001 per query, so 50 queries/day = about $0.05/day = under ₹5/day.

---

## Data and privacy

- Notes are stored in **each user's own browser localStorage** — you cannot see your friends' notes and they cannot see yours
- The owner API key is visible in the HTML source — anyone who opens View Source can see it. This is fine for a small trusted friend group, but do not share the link publicly or post it on social media
- If you want to fully hide the key, you need a backend proxy (like a Supabase Edge Function)

---

## Why PDF drag and drop doesn't work in preview

The app preview inside Claude's chat runs in a sandboxed iframe that blocks file system access. This is a Claude UI limitation — not a bug in the app. Once you open the downloaded file in a real browser tab or deploy it to Netlify, PDF upload, drag and drop, and image OCR all work perfectly.

---

## Tech stack

| Component | Details |
|-----------|---------|
| Frontend | Single HTML file — no framework, no build step |
| AI model | `claude-haiku-4-5` via Anthropic API |
| PDF parsing | PDF.js (loaded from CDN) |
| Image OCR | Claude Vision API |
| Storage | Browser localStorage (per device) |
| Rate limiting | localStorage daily counter (resets at midnight) |
| Deployment | Any static host — Netlify, GitHub Pages, or local |

---

## File structure

```
studyrag-share.html    ← the entire app
README.md              ← this file
```

---

## Limits on free Anthropic tier

New Anthropic accounts get $5 in free credits. At Claude Haiku pricing that's roughly 5,000 queries. More than enough to share with your college batch for exam season.

---

## License

MIT — free to use, modify, and share.
