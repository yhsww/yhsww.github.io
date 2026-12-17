<p align="center">
  <img src="header.svg" alt="Yhasmin S. — desenvolvedora backend e full stack" width="100%">
</p>

# Yhasmin S.

Software developer and Computer Science student at UECE (Fortaleza, Brazil). I build backend and full-stack applications in Java and Python, automate tests, and care about security from the start. I like projects where the result can be verified.

**Stack:** Python · Java · Spring Boot · Django · TypeScript · React · Kotlin · Docker · Playwright

**Open to:** software development internships and junior roles.

---

## Featured projects

### [Clínica Médica](https://github.com/yhsww/clinica-medica): full stack

Web system for a medical clinic: patients book appointments, doctors record the visit, and the admin manages the clinic.

- **Business rules:** daily limit per specialty, waitlist that is promoted when a visit is cancelled, billing with health plans, and one rating per completed visit.
- **Object-oriented design:** inheritance (`Paciente` and `Medico` extend `Usuario`) and polymorphism (each specialty sets its own limit and price).
- **Security:** JWT authentication with three roles (patient, doctor, admin).

Java 21 · Spring Boot · Spring Security · JWT · JPA · H2 · React 19 · TypeScript · Vite

### [Juice Shop Scenario Runner](https://github.com/yhsww/juice-shop-scenario-runner): test automation

Functional tests of OWASP Juice Shop, run end to end in the real interface with Playwright.

- **140 scenarios** across 6 domains, with screenshots, HAR files, and API calls captured for every step. Full runs on 28/11 and 05/12/2026: 140/140 passed (138/140 on a fresh clone, 05/12).
- **Evidence first:** each report links to the text that produced it, and each text links to the raw evidence. The test result comes from the execution, not from the LLM.
- **Blind review site** ([Juice Shop Review](https://github.com/yhsww/juice-shop-review)), built with Django 6.1: two evaluators review each scenario without seeing each other's answers, and a moderator compares them side by side. Includes agreement percentages, an append-only audit trail enforced by SQLite triggers, and security headers, login throttling, and a deployment check in CI.

Python · Playwright · pytest · Django · SQLite · Docker · GitHub Actions

---

## More projects

| Project | What it is | Stack |
|---|---|---|
| [n8n LLM Containment](https://github.com/yhsww/n8n-llm-containment) | Static analysis tool for n8n workflows that finds paths from LLM-controlled arguments to sensitive operations. Based on the paper *Pre-deployment Detection of Paths from LLM-Controlled Arguments to Sensitive Operations in n8n Workflows*, with a pilot count over 818 public templates (87% send the AI-filled field straight to the operation). | Python |
| [Controle de Gastos](https://github.com/yhsww/controle-de-gastos-android) | Android expense tracker built with Spec-Driven Development: requirements, design and tasks written first, one commit per task, 13 unit tests in CI. | Kotlin, Jetpack Compose, Room, MVVM |
| [Portfolio Contabilidade](https://github.com/yhsww/portfolio-contabilidade) | Responsive institutional site for an accounting firm (sample data). | Next.js, React, Tailwind |
| [SAST-LLM](https://github.com/yhsww/sast-llm) | Experiment: can LLMs turn static analysis (SAST) findings into structured security test cases? Compares direct prompting with RAG over CWE and OWASP WSTG, plus code context. | Python, SonarQube, RAG |
| [Loja Virtual](https://github.com/yhsww/loja-virtual) | Desktop store with a full purchase flow and an AI chatbot, integrated with a Python API. | Java 21, Swing, Maven, Gson |
| [Fruit Bot](https://github.com/yhsww/robo) | Multi-robot strategy game on a board with fruits, obstacles, rocks and bombs, with several game modes. | Java, JavaFX, Maven |
| [Biblioteca Poe](https://github.com/yhsww/biblioteca-poe) | Library management for the terminal: users, loans, returns and reports. | C |

---

## Skills

- **Languages:** Python, Java, Kotlin, TypeScript, C, SQL
- **Backend:** Spring Boot, Spring Security, JWT, JPA, Django, REST APIs
- **Frontend:** React, Next.js, Tailwind, Vite
- **Mobile:** Android, Jetpack Compose, Room
- **Testing & QA:** Playwright, pytest, end-to-end automation, CI with GitHub Actions
- **Tools:** Git, Docker, Maven, SQLite
- **Also:** application security (SAST, OWASP), LLM agent security, RAG

---

<p align="center">
  <a href="https://github.com/yhsww">GitHub</a> &nbsp;|&nbsp;
  <a href="https://www.linkedin.com/in/yhasmin-s">LinkedIn</a>
</p>
