<p align="center">
  <img src="assets/logo.svg" alt="InterviewAI logo" width="160" />
</p>

<h1 align="center">InterviewAI</h1>

<p align="center">Practise mock interviews out loud and get instant feedback on every answer.</p>

<p align="center">
  <a href="https://interviewai-iota-vert.vercel.app/">Live website</a>
</p>

<p align="center">
  English
</p>

<p align="center">
  <img alt="AI mock interview" src="https://img.shields.io/badge/AI-mock%20interview-20303c">
  <img alt="voice" src="https://img.shields.io/badge/voice-e4573d">
</p>

<p align="center">
  <a href="https://interviewai-iota-vert.vercel.app/">
    <img alt="Live site" src="https://img.shields.io/badge/Live%20site-e4573d?style=for-the-badge">
  </a>
  <a href="https://github.com/sajedrahmanorpo/mockInterviewPracticeWithAI/archive/refs/heads/main.zip">
    <img alt="Download ZIP" src="https://img.shields.io/badge/Download%20ZIP-20303c?style=for-the-badge">
  </a>
</p>


## Features

- **Two-colour, human design** — deep ink indigo and warm cream only (every other tone is a mix of the two), a redrawn set of unique SVG line icons with a speech-bubble-and-mic brand mark, and an editorial, notebook-like layout (dotted journey progress, taped paper-note question, stamp-seal report) that reads like a person made it, not a template
- **Fully responsive** — verified from small phones (320px) to wide desktop (1440px) with no sideways scrolling; touch targets stay thumb-friendly at every size
- **6 roles** — Android Developer, Frontend, Backend, Full-Stack, CSE / DSA, and HR / Behavioural
- **Your level, your pace** — Fresher / Junior / Mid-level, Easy / Medium / Hard, 5-question quick or 10-question full sessions
- **Adaptive interviewer** — difficulty adjusts to how you are doing, and follow-up questions are based on what your last answer actually said (or missed)
- **Voice or typing** — answer by speaking (live transcript you can edit before submitting) or by typing, with a timer and listen-to-question playback
- **Live coaching** — while you answer, gentle hints nudge you toward a complete answer shape (key points, example, result) before you submit
- **Instant feedback on every answer** — scored on Relevance / Technical, Structure, Communication, Depth / Example, and Confidence / Fluency, with what was strong, what was weak, and a **stronger version of your own answer** to learn from
- **Follow-ups and retries** — a weak answer earns a follow-up question, and any answer can be retried to raise its score
- **Final report** — overall score and grade, category breakdown, top weak areas, best and weakest answers, and a personalised next practice plan
- **Practice my weak areas** — one tap starts a focused session built from the topics and skills you scored lowest on
- **Connect real AI (optional)** — paste your own free Gemini API key and Gemini writes your questions and feedback; if it ever fails, the built-in engine takes over instantly so the interview never breaks. No key? The built-in engine is fully featured on its own
- **Progress dashboard** — past sessions, average and best score, day streak, and a score-trend chart. History is saved in your browser (localStorage) on this device, so it is still there when you come back — no sign-up
- **Downloadable report** — save any session report as a text file

## How it works

1. Pick a role, level, difficulty, question count, and answer mode. Optionally connect your own Gemini key for live AI questions and feedback.
2. Answer one question at a time — out loud or by typing. Live coaching hints help you shape the answer while you write or speak.
3. After each answer you get a scored breakdown with specific fixes and a stronger version of your answer, then retry, take the follow-up, or move on. The interviewer adapts the next question to you.
4. At the end, your report shows your weak areas and exactly what to practise next — or tap **Practice my weak areas** to drill them straight away. The session is saved to your dashboard automatically.

## Run locally

No build step and no dependencies — it is a single static page.

```bash
<h1 align="center">clone, then either open index.html in your browser, or serve it:</h1>
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Honest notes

- By default, questions and feedback come from a **built-in engine** in the page (curated question bank + rubric scoring: key-idea coverage, structure, filler words, examples, fluency) — no account or API key needed.
- If you connect **your own Gemini API key**, it is kept only in that tab's memory — never saved to disk or storage, and refreshing the page removes it. It is sent only to Google's Gemini API. Any error falls back to the built-in engine.
- Voice input and question playback use the browser's **Web Speech API**. Recognition works best in Chrome; if your browser or mic does not support it, typing always works, and the transcript is editable before you submit.
- Session history lives in your browser's localStorage on that device only. Clearing site data clears your history.

## Tech

Plain HTML, CSS, and JavaScript in one `index.html` — no framework, no build step. Deployed on Vercel.

## License

[MIT](LICENSE)

---

Made by Sajed Rahman
