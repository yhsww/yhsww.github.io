# Yhasmin S.

Computer Science student at UECE, working across software engineering, application security, and AI. I build tools that make testing and review more reliable, and I like projects where the evidence is visible.

**Currently:** automated functional testing with evidence, security of LLM agents in workflow tools, and LLM-assisted security analysis.

---

## Featured project

### [Juice Shop Scenario Runner](https://github.com/yhsww/juice-shop-scenario-runner)

Functional tests of OWASP Juice Shop, run end to end in the real interface with Playwright.

- **140 scenarios** across 6 domains, with screenshots, HAR files, and API calls captured for every step. Full runs on 28/11 and 05/12/2026: 140/140 passed (138/140 on a fresh clone, 05/12).
- **Evidence first:** each report links to the text that produced it, and each text links to the raw evidence. The test result comes from the execution, not from the LLM.
- **Blind review site** ([Juice Shop Review](https://github.com/yhsww/juice-shop-review)), built with Django 6.1: two evaluators review each scenario without seeing each other's answers, and a moderator compares them side by side. Includes agreement percentages between evaluators, an append-only audit trail enforced by SQLite triggers, and security headers, login throttling, and a deployment check in CI.

Python · Playwright · pytest · Django · SQLite · Docker · GitHub Actions

---

## Other projects

| Project | What it is | Stack |
|---|---|---|
| [n8n PoC](https://github.com/yhsww/n8n-poc-contencao-llm) | Research artifact for the paper *Pre-deployment Detection of Paths from LLM-Controlled Arguments to Sensitive Operations in n8n Workflows*: a PoC on a real n8n instance plus a pilot count over 818 public templates (87% send the AI-filled field straight to the operation). | Python, n8n, Docker |
| [Juice Shop Review](https://github.com/yhsww/juice-shop-review) | Django site for blind review of the 140 Juice Shop scenarios: two independent evaluators, side-by-side moderation, agreement percentages, PDF/CSV reports. | Python, Django, SQLite |
| [Controle de Gastos](https://github.com/yhsww/controle-de-gastos-android) | Android expense tracker built with Spec-Driven Development: requirements, design and tasks written first, one commit per task, 13 unit tests in CI. | Kotlin, Jetpack Compose, Room, MVVM |
| [SAST-LLM](https://github.com/yhsww/sast-llm) | Experiment: can LLMs turn static analysis (SAST) findings into structured security test cases? Compares direct prompting with RAG over CWE and OWASP WSTG, plus code context. | Python, SonarQube, RAG |
| [Loja Virtual](https://github.com/yhsww/loja-virtual) | Desktop store with a full purchase flow and an AI chatbot, integrated with a Python API. | Java 21, Swing, Maven, Gson |
| [Clinica Medica](https://github.com/yhsww/clinica-medica) | Clinic management system: scheduling with waitlist rules, DTOs, controllers and authentication flows, frontend in progress. | Java |
| [Fruit Bot](https://github.com/yhsww/robo) | Multi-robot strategy game on a board with fruits, obstacles, rocks and bombs, with several game modes. | Java, JavaFX, Maven |
| [Jogo de tabuleiro](https://github.com/yhsww/jogo-tabuleiro) | Multiplayer board game. | Java |
| [Biblioteca Poe](https://github.com/yhsww/biblioteca-poe) | Library management for the terminal: users, loans, returns and reports. | C |
| [Arquivos](https://github.com/yhsww/arquivos) | Manager for student reports and grades. | Java |

---

## Skills

- **Languages:** Python, Java, Kotlin, C, SQL
- **Testing & QA:** end-to-end automation, regression evidence, blind review workflows
- **Security:** SAST, LLM agent security, secure configuration, threat-aware design
- **Tools:** Git, GitHub Actions, Docker, Django, Playwright, Maven, n8n, Jetpack Compose
- **Interests:** LLMs and generative AI, security research, software testing

---

<p align="center">
  <a href="https://github.com/yhsww">GitHub</a> &nbsp;|&nbsp;
  <a href="https://www.linkedin.com/in/yhasmin-s">LinkedIn</a>
</p>
