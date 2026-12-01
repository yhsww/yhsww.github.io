# Yhasmin S.

Computer Science student at UECE, working across software engineering, application security, and AI. I build tools that make testing and review more reliable, and I like projects where the evidence is visible.

**Currently:** automated functional testing with evidence, LLM-assisted security analysis, and blind peer review workflows.

---

## Featured project

### [Juice Shop Execution](https://github.com/yhsww/juice-shop-execution)

Functional tests of OWASP Juice Shop, run end to end in the real interface with Playwright.

- **140 scenarios** across 6 domains, with screenshots, HAR files, and API calls captured for every step. Latest full run: 140/140 passed.
- **Evidence first:** each report links to the text that produced it, and each text links to the raw evidence. The test result comes from the execution, not from the LLM.
- **Blind review site** ([review-app](https://github.com/yhsww/juice-shop-execution/tree/main/review-app)), built with Django 6.1: two evaluators review each scenario without seeing each other's answers, and a moderator compares them side by side. Includes Cohen's kappa, an append-only audit trail enforced by SQLite triggers, and security headers, login throttling, and a deployment check in CI.

Python · Playwright · pytest · Django · SQLite · Docker · GitHub Actions

---

## Other projects

| Project | What it is | Stack |
|---|---|---|
| [SAST-LLM](https://github.com/yhsww/sast-llm) | Experiment: can LLMs turn static analysis (SAST) findings into structured security test cases? Compares direct prompting with RAG over CWE and OWASP WSTG, plus code context. | Python, SonarQube, RAG |
| [Loja Virtual](https://github.com/yhsww/loja-virtual) | Desktop store with a full purchase flow and an AI chatbot, integrated with a Python API. | Java 21, Swing, Maven, Gson |
| [Clinica Medica](https://github.com/yhsww/clinica-medica) | Clinic management system: backend with DTOs, controllers and authentication flows, frontend in progress. | Java |
| [Fruit Bot](https://github.com/yhsww/robo) | Multi-robot strategy game on a board with fruits, obstacles, rocks and bombs, with several game modes. | Java, JavaFX, Maven |
| [Jogo de tabuleiro](https://github.com/yhsww/jogo-tabuleiro) | Multiplayer board game. | Java |
| [Biblioteca Poe](https://github.com/yhsww/biblioteca-poe) | Library management for the terminal: users, loans, returns and reports. | C |
| [Arquivos](https://github.com/yhsww/arquivos) | Manager for student reports and grades. | Java |

---

## Skills

- **Languages:** Python, Java, C, SQL
- **Testing & QA:** end-to-end automation, regression evidence, blind review workflows
- **Security:** SAST, secure configuration, threat-aware design
- **Tools:** Git, GitHub Actions, Docker, Django, Playwright, Maven
- **Interests:** LLMs and generative AI, security research, software testing

---

<p align="center">
  <a href="https://github.com/yhsww">GitHub</a> &nbsp;|&nbsp;
  <a href="https://www.linkedin.com/in/yhasmin-s">LinkedIn</a>
</p>
