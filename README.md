# CodeQor IT Company Agents

An IT-company multi-agent app by **Sreejith**. He is the Owner; he gives work only to the **Main Agent**, and the Main Agent leads **20 specialist agents** across 5 departments, assigns the work, reviews every output, and returns the result.

Live: https://sreejithsureshkumar7-sketch.github.io/codeqor-it-company-agents/?v=2

## Company structure

- **Owner / Leader:** Sreejith — gives work to the Main Agent only
- **Main Agent (Team Leader):** plans the task, assigns work to the agents, coordinates, reviews, and delivers the final result
- **20 Specialist Agents:**
  - Product: Product Manager, Business Analyst, Research Agent
  - Design: UI/UX Designer, Brand Designer, Content Writer
  - Engineering: System Architect, Frontend Developer, Backend Developer, Database Engineer, API Engineer, Mobile Developer, DevOps Engineer
  - Quality & Security: QA Tester, Security Engineer, Performance Engineer
  - Business: Data Analyst, Marketing Agent, Proposal / Client Agent, Documentation & Support Agent

## Features (v2 — App Build Mode)

- **Style 8 Virtual Office Floor:** Owner Cabin, Main Agent Cabin, department rooms, and a desk for every agent with live status (Working / In queue / Done / Failed / Standby). Tap any desk to see that agent's assignment and output
- **Report Work:** agents plan and the Main Agent gives one final report (copy / download .md)
- **Build App / Project:** agents build their parts, the Main Agent assembles the **complete project** — file tree with tap-to-view code, **Preview App** (sandboxed, Mobile/Desktop), **Download Project ZIP** with phone fallback link, and a final report
- **20 grouped stacks with stack lock:** Web (HTML/CSS/JS, TypeScript, React, Next.js, Vue, Angular), Backend (Node/Express, Python, Java, PHP, C, C++), Mobile (Flutter, React Native), Database (SQL, MySQL, MongoDB), Full Stack (Full Stack, MERN, Python Full Stack). The app is built only in the selected stack; a mismatch warning with retry appears if the assembly violates it
- **GitHub Push panel for generated projects:** repo name auto-slugged (editable, validated), Public/Private, description, secret scan that blocks the push package if a possible key/token/password is found, push-package ZIP + copied repo details + GitHub new-repo page opened prefilled, clear upload/Pages steps, and an "Ask Muse to push + deploy" button that copies a ready message for Muse. No token or password is asked or stored in the app; the app never claims it pushed by itself
- **Full Company mode:** all 20 agents work. **Smart Team mode:** the Main Agent picks only the needed agents, the rest stay on Standby
- Agents run as separate calls (4 at a time, queue visible); statuses come from real work events, never fake progress. Elapsed timer during runs
- Stop button, automatic + manual retry for failed agents, assembly retry if project files cannot be read
- Run history (including built project files) saved on your device only; reopening a build restores preview, ZIP and the GitHub panel
- English | தமிழ் interface toggle, mobile-first design, every button works

## How to use

1. Choose **Report Work** or **Build App / Project** (pick the stack for builds).
2. Write your task for the Main Agent, for example: "Tea shop billing app build pannu".
3. Pick Full Company or Smart Team.
4. Press **Start Company Work** and watch the office floor.
5. For builds: preview the app, download the Project ZIP, or use the GitHub Push panel.

Agents produce plans, code, content, and reports. They do not deploy, publish, email, or create accounts by themselves — live deploy stays with the Owner's approval via Muse.
