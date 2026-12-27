<div align="center">

# 🎙️ Naman

**A voice assistant for Windows and Telegram that also runs a job-search agent team**

<img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" /> <img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white" alt="LangGraph" /> <img src="https://img.shields.io/badge/Groq-F55036?style=for-the-badge" alt="Groq" /> <img src="https://img.shields.io/badge/Gemini-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white" alt="Gemini" /> <img src="https://img.shields.io/badge/Whisper-412991?style=for-the-badge&logo=openai&logoColor=white" alt="Whisper" /> <img src="https://img.shields.io/badge/MCP-0B1628?style=for-the-badge" alt="MCP" /> <img src="https://img.shields.io/badge/Telegram-26A5E4?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram" /> <img src="https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white" alt="SQLite" />

<img src="https://img.shields.io/badge/%F0%9F%94%92_Code-Available_on_request-F43F5E?style=for-the-badge" alt="Code available on request" />

<img src="media/naman-teaser.gif" width="100%" alt="Naman in 15 seconds: it finds jobs, scores them, writes the email and checks every claim" />

▶️ **[Watch the v0.14 update (MP4, 76 s)](media/naman-v0.14.mp4)** · [First launch video](media/naman-launch.mp4)

</div>

<!-- headline -->
- **1,004** application emails sent in 11 weeks, with replies from about **40** people and companies
- Bounce rate cut from **9.5% to 4.9%**
- **1,650** automated tests pass

[**Watch the demo (76 s)**](media/naman-v0.14.mp4) · [**Ask for a walkthrough**](mailto:sharman48520@gmail.com) · [**Research notes**](docs/RESEARCH_NOTES.md)
<!-- /headline -->

> 🔒 **Code available on request.** The source is private; this page shows what Naman does and how it is built. Email [sharman48520@gmail.com](mailto:sharman48520@gmail.com) for a code walkthrough or a live demo.

## 🆕 New in v0.14 (10 Dec 2026): it applies for you

<a href="media/naman-v0.14.mp4"><img src="media/naman-v0.14-thumb.jpg" width="100%" alt="Naman v0.14 update video" /></a>

- **Applies by itself** on Internshala, Naukri, Indeed, Unstop, Shine, Wellfound and six more boards, on company career pages and on Google Forms linked in posts. It fills the form, uploads the résumé, presses Submit and keeps a screenshot as proof.
- **Moves like a person:** its own cursor moves on a curve, types letter by letter and clicks, in Chrome, while you keep working.
- **A supervisor agent checks every application first:** a wrong role, a date that has passed, an unpaid internship or a company it already applied to is stopped.
- **Learns what gets answers:** sites that reply go first; it finds freshly funded startups and sends a weekly skill-gap report.
- **Your verified résumé first;** a tailored copy only below a 50% match, from your facts only, with a one-page cover letter.
- **New control center:** live status, charts, a Ctrl+K command bar and in-app notifications. Telegram is now optional.

**The week to 10 Dec 2026:** 74 applications, 15 replies from people, 8 interviews and offers.

## Problem statement

Job hunting as a student means searching many sites every day, writing a fresh email for each role and
tracking replies, while also studying and working. At the same time, controlling a laptop by voice in
Hinglish is still clumsy.

## ✨ What it does

**🗣️ A voice assistant for your laptop**
- Say the wake word: it opens apps, controls the laptop, sets reminders and tracks tasks
- Works from your phone through Telegram
- A LangGraph agent with memory; anything risky waits for your approval first

**💼 A job-search team that works while you do**
- Finds openings on LinkedIn, Internshala, Unstop, Shine, remote job boards and company careers pages
- Scores each job against your profile and filters out scams and roles that don't fit
- Writes each application email from your own verified facts, then checks every claim before it is sent
- Sends at a steady pace from your Gmail, applies on job boards and careers forms by itself, and reads the replies
- Turns interviews and requests in your inbox into tasks for you

## 🏗️ How it's built

<img src="media/architecture.svg" width="100%" alt="Naman's agents: sources feed Sourcing, then Matching, which routes jobs to Drafts, Careers forms or the Jobs page; a Supervisor watches every agent" />

- **Agents in parallel:** sourcing, matching, drafting, sending, careers forms, inbox and a supervisor, each in its own thread with work queues
- **Free tiers only:** Groq and Gemini models with a shared daily AI budget and automatic fallback between models
- **Safety first:** a kill switch, a bounce-rate pause, a daily send cap and fixed sending hours; nothing risky happens without approval
- **Control center:** a local web panel for jobs, emails, mailbox, pipeline, tasks and agent health

## 📸 Screens

<sub>Screens use sample data.</sub>

<table>
<tr><td width="50%" align="center"><img src="media/screens/naman_01-intro.png" width="100%" alt="Intro" /><br/><sub>Intro</sub></td><td width="50%" align="center"><img src="media/screens/naman_02-voice.png" width="100%" alt="Voice control" /><br/><sub>Voice control</sub></td></tr>
<tr><td width="50%" align="center"><img src="media/screens/naman_03-job-search.png" width="100%" alt="Finds and scores jobs" /><br/><sub>Finds and scores jobs</sub></td><td width="50%" align="center"><img src="media/screens/naman_04-outreach-draft.png" width="100%" alt="Writes the email" /><br/><sub>Writes the email</sub></td></tr>
<tr><td width="50%" align="center"><img src="media/screens/naman_05-claim-check.png" width="100%" alt="Checks every claim" /><br/><sub>Checks every claim</sub></td><td width="50%" align="center"><img src="media/screens/naman_06-telegram.png" width="100%" alt="Works from your phone" /><br/><sub>Works from your phone</sub></td></tr>
<tr><td width="50%" align="center"><img src="media/screens/naman_07-control-center.png" width="100%" alt="Control center" /><br/><sub>Control center</sub></td></tr>
</table>

## Features

- Wake-word voice control of Windows: open apps, control the laptop, reminders and tasks.
- Telegram control from the phone.
- Job search across LinkedIn, Internshala, Unstop, Shine, remote boards and careers pages.
- Job scoring against my profile, with scam and poor-fit filtering.
- Application emails written only from verified facts, with every claim checked before sending.
- Paced sending from Gmail, careers-form filling and reply reading.
- Interviews and requests in the inbox turned into tasks.
- Browser agent (v0.14): applies by itself on 12 job boards, company career pages and Google Forms, with a supervisor agent that checks every application first.

## Architecture

![Naman architecture](media/architecture.svg)

Sourcing, matching, drafting, sending, careers forms, inbox and a supervisor run as parallel agents with work
queues, under a shared daily AI budget and a kill switch.

## Tech stack

Python, LangGraph, Groq, Gemini, Whisper, MCP, Gmail API, Telegram Bot API, SQLite.

## Results

The launch video and screens above show the full flow end to end on sample data.

In the week to 10 Dec 2026, Naman sent 74 applications and got 15 replies from people and 8 interviews and offers.

---

<div align="center"><sub>Built by <a href="https://github.com/Mokshitsharma">Mokshit Sharma</a> · <a href="https://mokshitsharma27.vercel.app/">Portfolio</a> · <a href="https://www.linkedin.com/in/mokshit-sharma-75b5ab305">LinkedIn</a></sub></div>

<!-- 8-layer -->
