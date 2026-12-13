<div align="center">

<img src="https://raw.githubusercontent.com/VirenayChauhan/VirenayChauhan/main/assets/header.svg" width="100%" alt="Virenay Chauhan — B.Tech CSE, DIT University, Dehradun" />

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=19&pause=1400&color=8FA0FF&center=true&vCenter=true&width=760&lines=I%20break%20systems%20to%20understand%20them%2C%20then%20rebuild%20them%20safer.;Python%20%C2%B7%20Flask%20%C2%B7%20FastAPI%20%C2%B7%20C%20%C2%B7%20SQL%20%C2%B7%20a%20little%20Java" alt="typing" />

</div>

---

I'm a first-year Computer Science student at **DIT University, Dehradun**. Most of what I know comes from breaking things and then rebuilding them — writing tools that explain *why* something is dangerous instead of just flagging it, and building ranges where agents attack and defend real code.

**Focus areas** — applied security tooling, Python backends (Flask, FastAPI), evidence-first interfaces.

**Currently learning** — C, data structures, a bit of Java.

**Open to** — internship opportunities.

---

## Recent Projects:

### PhishGuard — phishing link & email checker
> Evidence-first verdicts and India-specific scam detection — a checker that shows its work.

[![Live demo](https://img.shields.io/badge/Live%20demo-phisguard--five.vercel.app-0A0F1C?style=for-the-badge&logo=vercel&logoColor=8FA0FF)](https://phisguard-five.vercel.app)
[![Source](https://img.shields.io/badge/Source-PhishGuard-0A0F1C?style=for-the-badge&logo=github&logoColor=8FA0FF)](https://github.com/VirenayChauhan/phisguard)

A Flask application that analyses suspicious URLs and raw `.eml` messages:

- **URL analysis** — live RDAP, DNS and TLS lookups, plus lexical signals that fire before any network call returns
- **Email forensics** — real DKIM/SPF/DMARC checks, Reply-To and Return-Path mismatch detection, payment-identifier flags
- **Evidence, not guesses** — every verdict carries the signals behind it, their weight, and what was *not* observed

Built with **Garv Pahwa** and **Anshul Rawat**, deployed on Vercel.

---

### SentinelArena — two AI agents fight over one broken API
> An isolated cyber range where a red agent attacks a deliberately vulnerable service and a blue agent detects, patches and proves the fix.

[![Live demo](https://img.shields.io/badge/Live%20demo-sentinal--ai--delta.vercel.app-0A0F1C?style=for-the-badge&logo=vercel&logoColor=8FA0FF)](https://sentinal-ai-delta.vercel.app)
[![Source](https://img.shields.io/badge/Source-SentinelArena-0A0F1C?style=for-the-badge&logo=github&logoColor=8FA0FF)](https://github.com/VirenayChauhan/sentinalAI)

<img src="https://raw.githubusercontent.com/VirenayChauhan/VirenayChauhan/main/assets/sentinelarena.svg" width="100%" alt="SentinelArena — red agent attacking, blue agent patching, one target API" />

**Red** reads the API map, sends a single quote, and follows the leaked SQLite error into a `UNION SELECT` that walks off with the flag. **Blue** is already tailing the access log, fires on two independent signals — a `5xx` plus injection markers — rewrites the string-built query into a parameterized one, runs `pytest`, redeploys, then replays the exact attack to prove containment.

- **Nothing is scripted downstream of the flaw** — the injection, the source patch, the test run, the restart and the clean replay all actually happen
- **Honest scoring** — a match records breach time *and* remediation time, and Blue only wins if the replay comes back clean
- **Live or rehearsed** — Groq-backed tool-calling agents when a key is present, deterministic traces when it isn't, so CI and demos always finish
- **Local-first isolation** — Docker Engine API or plain subprocesses; the target binds to localhost and never touches anything outside the range

Built with **FastAPI**, **Next.js**, **SQLite**, **pytest** and **Groq** `openai/gpt-oss-120b`.

```bash
SANDBOX_MODE=local LLM_MODE=scripted .venv/bin/python scripts/smoke_sim.py
# breach @ 3.7s · remediated @ 7.4s · winner: blue
```

---

### Watched — the screen that guards itself
> A privacy filter as software, not plastic. Your webcam counts faces, never identities — and the moment a second one leans in, the document blurs.

[![Live demo](https://img.shields.io/badge/Live%20demo-watched--zeta.vercel.app-0A0F1C?style=for-the-badge&logo=vercel&logoColor=8FA0FF)](https://watched-zeta.vercel.app)
[![Source](https://img.shields.io/badge/Source-Watched-0A0F1C?style=for-the-badge&logo=github&logoColor=8FA0FF)](https://github.com/VirenayChauhan/watched)

<img src="https://raw.githubusercontent.com/VirenayChauhan/VirenayChauhan/main/assets/watched.svg" width="100%" alt="Watched — a guarded document blurring as a second face enters the webcam frame, with latency and audit trail" />

A Next.js app where the protected surface is a real document. Face detection runs on-device through a self-hosted MediaPipe BlazeFace model; the shield flips a `data-shield` attribute on `<html>` and the blur is pure CSS, deliberately outside React so a re-render can't delay it.

- **It measures the room, not the person** — counts and transitions only; the telemetry schema has no field that can hold pixels and rejects unknown keys with a `422`
- **A second screen** — open the session code on your phone for a live face count, sparkline, remote kill switch, and a post-session report with JSON/CSV export
- **Hysteresis, not strobing** — the shield engages on the first frame over the threshold and releases only after the room has been calm, so a turning head doesn't flicker the screen
- **Honest about limits** — phone cameras and screenshots still see the screen. It's a speed bump with a receipt, not a vault

Built with **Next.js 15**, **React 19**, **TypeScript**, **Postgres (Neon)**, **zod** and **MediaPipe**, with an optional **Electron** desktop build.

---

### Orbital Tracker — a live 3D satellite globe
> Ten thousand satellites, propagated with real SGP4, rendered at 60 fps without touching the main thread.

[![Live demo](https://img.shields.io/badge/Live%20demo-orbital--tracker--ochre.vercel.app-0A0F1C?style=for-the-badge&logo=vercel&logoColor=8FA0FF)](https://orbital-tracker-ochre.vercel.app)
[![Source](https://img.shields.io/badge/Source-Orbital%20Tracker-0A0F1C?style=for-the-badge&logo=github&logoColor=8FA0FF)](https://github.com/VirenayChauhan/orbital-tracker)

<img src="https://raw.githubusercontent.com/VirenayChauhan/VirenayChauhan/main/assets/orbital-tracker.svg" width="100%" alt="Orbital Tracker — a wireframe Earth ringed by orbit tracks beside a mission control telemetry card" />

A `globe.gl` scene fed by a dedicated Web Worker. Positions cross the thread boundary as flat `Float32Array` buffers whose ownership is *transferred*, never cloned, in a ping-pong pair — so the worker fills one while the renderer reads the other. React never re-renders on satellite motion.

- **The hot path got measured, then halved** — computing the Julian date once per tick and using an allocation-free geodetic solver took a 10k-object propagation tick from ~27.9 ms to ~14.2 ms, verified against `satellite.js` at nine epochs from −7 to +7 days with zero delta
- **Particles written directly** — updating `BufferAttribute`s imperatively replaced re-digesting `particlesData` every frame, dropping the upload to ~0.6 ms and removing thousands of temporary objects per frame
- **It works offline** — a procedural Earth with no texture CDN, an IndexedDB TTL cache, and a bundled 125-object fallback catalog that keeps layers, search and predictions alive when CelesTrak can't be reached
- **Orbits drawn honestly** — LEO gets an Earth-fixed trajectory, MEO/GEO a fixed-GMST inertial one, because a GEO Earth-fixed track would sit still and look broken

Built with **Next.js**, **TypeScript**, **three.js**, **globe.gl**, **satellite.js** and **Tailwind CSS**.

---

### secret-guard — the secret never reaches the commit

> A pre-commit scanner that reads only what you staged, catches the key, and kills the commit before git writes it into history.

[![PyPI](https://img.shields.io/badge/PyPI-py--secret--guard-0A0F1C?style=for-the-badge&logo=pypi&logoColor=8FA0FF)](https://pypi.org/project/py-secret-guard/)
[![Source](https://img.shields.io/badge/Source-secret--guard-0A0F1C?style=for-the-badge&logo=github&logoColor=8FA0FF)](https://github.com/VirenayChauhan/project-2)

<img src="https://raw.githubusercontent.com/VirenayChauhan/VirenayChauhan/main/assets/secret-guard.svg" width="100%" alt="secret-guard — a staged AWS key caught by the pre-commit hook, verdict: commit blocked" />

Git is append-only. Once a secret lands in a commit, `rm`-ing it in the next one leaves it in `.git/objects` forever — so the only cheap moment to catch it is *before* the commit exists. `secret-guard` hangs off the pre-commit hook, scans staged additions, and returns a non-zero exit that aborts the commit.

- **It reads the staged content, not the working tree** — the diff being committed is what gets scanned, including deletion-only changes and forbidden filenames that produce no added lines at all
- **Two engines, ranked by confidence** — ~20 provider regex rules (AWS, GitHub, Stripe, OpenAI, Slack, JWTs, private keys, DB URIs, and more) plus Shannon-entropy detection that only fires when the line carries suspicious context, so UUIDs and git SHAs stay quiet
- **Secrets are never printed in full** — every format masks the value (`AKIA************MPLE`, a DB password, an Azure `AccountKey`), because a scanner that echoes the key into CI logs has just leaked it somewhere new
- **Fewer false positives on purpose** — `--ignore-comments` is string- and span-aware (a real key before a trailing comment still fires, `"https://…"` is not a comment), and a baseline file quiets known legacy findings without hiding new ones
- **Edit history is scannable too** — `scan-history` walks past commits and points at `git filter-repo`, for the secrets that got in before the hook existed

Ships as an interactive Command Matrix, a pre-commit-framework hook, and a SARIF path into GitHub Code Scanning. Published to PyPI as `py-secret-guard`, MIT licensed, Python 3.11+.

---

## Toolbox

![Python](https://img.shields.io/badge/Python-0A0F1C?style=flat-square&logo=python&logoColor=8FA0FF)
![Flask](https://img.shields.io/badge/Flask-0A0F1C?style=flat-square&logo=flask&logoColor=8FA0FF)
![FastAPI](https://img.shields.io/badge/FastAPI-0A0F1C?style=flat-square&logo=fastapi&logoColor=8FA0FF)
![Next.js](https://img.shields.io/badge/Next.js-0A0F1C?style=flat-square&logo=nextdotjs&logoColor=8FA0FF)
![React](https://img.shields.io/badge/React-0A0F1C?style=flat-square&logo=react&logoColor=8FA0FF)
![TypeScript](https://img.shields.io/badge/TypeScript-0A0F1C?style=flat-square&logo=typescript&logoColor=8FA0FF)
![C](https://img.shields.io/badge/C-0A0F1C?style=flat-square&logo=c&logoColor=8FA0FF)
![SQLite](https://img.shields.io/badge/SQLite-0A0F1C?style=flat-square&logo=sqlite&logoColor=8FA0FF)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-0A0F1C?style=flat-square&logo=postgresql&logoColor=8FA0FF)
![HTML5](https://img.shields.io/badge/HTML5-0A0F1C?style=flat-square&logo=html5&logoColor=8FA0FF)
![CSS3](https://img.shields.io/badge/CSS3-0A0F1C?style=flat-square&logo=css3&logoColor=8FA0FF)
![Java](https://img.shields.io/badge/Java-0A0F1C?style=flat-square&logo=openjdk&logoColor=8FA0FF)
![Git](https://img.shields.io/badge/Git-0A0F1C?style=flat-square&logo=git&logoColor=8FA0FF)
![Linux](https://img.shields.io/badge/Linux-0A0F1C?style=flat-square&logo=linux&logoColor=8FA0FF)

---

## Activity

<div align="center">

<img height="165" src="https://github-readme-stats.vercel.app/api?username=VirenayChauhan&show_icons=true&include_all_commits=true&theme=transparent&hide_border=true&title_color=8FA0FF&icon_color=8FA0FF&text_color=C9D1D9&rank_icon=github" alt="GitHub stats" />
<img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=VirenayChauhan&layout=compact&langs_count=6&theme=transparent&hide_border=true&title_color=8FA0FF&text_color=C9D1D9" alt="Top languages" />

<img src="https://streak-stats.demolab.com?user=VirenayChauhan&theme=transparent&hide_border=true&ring=8FA0FF&fire=8FA0FF&currStreakNum=C9D1D9&currStreakLabel=8FA0FF&sideNums=C9D1D9&sideLabels=C9D1D9&dates=6B7280" alt="Streak" />

<img width="100%" src="https://github-readme-activity-graph.vercel.app/graph?username=VirenayChauhan&bg_color=0A0F1C&color=8FA0FF&line=8FA0FF&point=E2E8F0&area=true&hide_border=true&custom_title=Contribution%20graph" alt="Contribution graph" />

</div>

---

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/VirenayChauhan/VirenayChauhan/output/github-snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/VirenayChauhan/VirenayChauhan/output/github-snake.svg" />
  <img alt="Contribution snake" src="https://raw.githubusercontent.com/VirenayChauhan/VirenayChauhan/output/github-snake.svg" width="100%" />
</picture>

</div>

---

<div align="center">

[![LinkedIn](https://img.shields.io/badge/LinkedIn-virenay--chauhan-0A0F1C?style=flat-square&logo=linkedin&logoColor=8FA0FF)](https://linkedin.com/in/virenay-chauhan-6a86a721a)

<img src="https://komarev.com/ghpvc/?username=VirenayChauhan&style=flat-square&color=8FA0FF&label=profile+views" alt="Profile views" />

</div>
