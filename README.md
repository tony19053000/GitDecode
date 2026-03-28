```
   ██████╗ ██╗████████╗██████╗ ███████╗ ██████╗ ██████╗ ██████╗ ███████╗
  ██╔════╝ ██║╚══██╔══╝██╔══██╗██╔════╝██╔════╝██╔═══██╗██╔══██╗██╔════╝
  ██║  ███╗██║   ██║   ██║  ██║█████╗  ██║     ██║   ██║██║  ██║█████╗  
  ██║   ██║██║   ██║   ██║  ██║██╔══╝  ██║     ██║   ██║██║  ██║██╔══╝  
  ╚██████╔╝██║   ██║   ██████╔╝███████╗╚██████╗╚██████╔╝██████╔╝███████╗
   ╚═════╝ ╚═╝   ╚═╝   ╚═════╝ ╚══════╝ ╚═════╝ ╚═════╝ ╚═════╝ ╚══════╝
```

<div align="center">

**Decode GitHub repositories into recruiter-ready project narratives, resume bullets, and interview prep.**

[🔴 Live Demo](https://gitdecode.onrender.com) **·** [📦 Source Code](https://github.com/tony19053000/GitDecode)

---

*You built the project. Let GitDecode help you explain it.*

</div>

---

## The Problem No One Talks About

Here's a pattern that plays out thousands of times every hiring season:

> A developer spends weeks building something real — auth flows, database schemas, API integrations, the whole thing. Then they open their resume, stare at the bullet point section, and type something like *"Built a full-stack web application using React and Node.js."*
>
> That tells a recruiter absolutely nothing.

The gap between **building software** and **explaining software** is a completely different skill. Most CS programs never teach it. Most developers never practice it. And it quietly costs people interviews they were technically qualified for.

**GitDecode exists to close that gap.**

You give it a repo. It reads your code — the structure, the stack, the patterns, the decisions you made. Then it hands you back a project summary written for recruiters, resume bullets tied to real implementation details, and interview talking points grounded in what you actually built.

No more staring at a blank resume wondering how to describe your own work.

---

## How It Works

```
   ┌─────────────────┐
   │  Paste Repo URL  │
   └────────┬─────────┘
            │
            ▼
   ┌─────────────────┐
   │  Clone & Validate│
   └────────┬─────────┘
            │
            ▼
   ┌─────────────────────────┐
   │  Analyze Codebase        │
   │  → structure, languages  │
   │  → patterns, decisions   │
   └────────┬─────────────────┘
            │
            ▼
   ┌─────────────────────────┐
   │  Build Context for AI    │
   │  → assemble signals      │
   │  → feed to Gemini        │
   └────────┬─────────────────┘
            │
            ▼
   ┌─────────────────────────────────┐
   │  Generate Output                 │
   │  → Project Summary               │
   │  → Resume Bullet Points          │
   │  → Interview Talking Points      │
   └──────────────────────────────────┘
```

The whole pipeline runs in seconds. You paste a public GitHub URL, and GitDecode does the rest — no sign-ups, no config, no friction.

---

## Features

GitDecode isn't trying to do everything. It does one thing and does it well:

**`Repo Analysis`** — Clones any public GitHub repository and scans it for structure, languages used, and implementation patterns buried in the code.

**`AI-Powered Generation`** — Feeds structured codebase context into Google Gemini to produce output that's actually grounded in what you built, not generic filler.

**`Project Summary`** — A clean, recruiter-facing description of your project. What it does, how it works, why it matters — written in language that non-technical readers can follow.

**`Resume Bullets`** — Specific, quantifiable-where-possible bullet points pulled from real code signals. No more "utilized React to build a frontend."

**`Interview Prep`** — Talking points and technical discussion material so you can walk into an interview and speak confidently about your own project.

**`Health Monitoring`** — Includes a `/health` endpoint for uptime checks and service monitoring in production.

---

## Tech Stack

```
┌────────────────────────────────────────────┐
│              GitDecode Stack               │
├──────────────┬─────────────────────────────┤
│  Backend     │  FastAPI, Python            │
│  Frontend    │  Jinja2, HTML, CSS, JS      │
│  AI Engine   │  Google Gemini              │
│  Server      │  Uvicorn                    │
│  Container   │  Docker                     │
└──────────────┴─────────────────────────────┘
```

FastAPI handles the backend logic and routing. Jinja2 templates serve the frontend with server-side rendering — no heavy JavaScript framework, just clean HTML/CSS/JS. Gemini does the heavy lifting on the generation side. The whole thing is containerized with Docker and deployed on Render.

---

## Local Setup

Get it running locally in under two minutes:

```bash
# Clone the repository
git clone https://github.com/tony19053000/GitDecode.git
cd GitDecode

# Set up a virtual environment
python3 -m venv .venv
source .venv/bin/activate

# Install dependencies
pip install --upgrade pip
pip install -r requirements.txt
```

Next, create a `.env` file in the project root. You'll need your **Gemini API key** along with a few basic app settings (environment mode, session secret, AI provider config). Check `.env.example` or the repo docs for the exact fields.

Then fire it up:

```bash
uvicorn app:app --host 0.0.0.0 --port 8080 --reload
```

Open [http://localhost:8080](http://localhost:8080) and paste in a repo URL.

---

## Why This Project Matters

There's a real disconnect in the developer hiring pipeline. Students and early-career developers build genuinely impressive things — authentication systems, database architectures, deployment pipelines — and then describe them with the same five generic resume phrases everyone else uses.

The issue was never the quality of their work. It was always the translation layer. Turning code into professional language is a completely separate skill from writing code, and almost nobody practices it.

GitDecode sits right at that intersection. It combines backend engineering, AI integration, and a practical career use case into a single working tool. It doesn't just *exist* as a portfolio piece — it solves a problem that the developer who built it (and thousands of others) actually face.

---

## License & Attribution

This project is distributed under the **MIT License**. See the [`LICENSE`](LICENSE) file for details.

GitDecode is adapted and customized from an earlier MIT-licensed open-source project. The original license and attribution have been preserved in this repository.

---

<div align="center">

**Stop underselling your work.**

[Try GitDecode →](https://gitdecode.onrender.com)

</div>
