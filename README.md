<img src="assets/banner.svg" width="100%" alt="Yassine Hzemi, AI & Data Engineer. I build Claude-powered agents and data platforms that turn plain-language requests into finished work. Based in Tunis, Tunisia, working at Qualipro.">

<p>
  <a href="https://www.linkedin.com/in/yassine-hzemi/"><img src="https://img.shields.io/badge/LinkedIn-yassine--hzemi-143A75?style=for-the-badge&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0iI0Q5QTkzRiI%2BPHBhdGggZD0iTTQgOWgzLjV2MTFINHpNNS43NSAzLjVhMiAyIDAgMSAxIDAgNCAyIDIgMCAwIDEgMC00ek05LjUgOWgzLjR2MS42Yy41LS45IDEuNy0xLjkgMy42LTEuOSAzLjYgMCA0LjMgMi4zIDQuMyA1LjRWMjBoLTMuNXYtNS4yYzAtMS4zIDAtMi45LTEuOC0yLjlzLTIuMSAxLjQtMi4xIDIuOFYyMEg5LjV6Ii8%2BPC9zdmc%2B" alt="LinkedIn: yassine-hzemi"></a>
  <a href="mailto:Hzemi.Yassine@outlook.com"><img src="https://img.shields.io/badge/Email-Hzemi.Yassine@outlook.com-143A75?style=for-the-badge&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSIjRDlBOTNGIiBzdHJva2Utd2lkdGg9IjIiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCI%2BPHJlY3QgeD0iMiIgeT0iNCIgd2lkdGg9IjIwIiBoZWlnaHQ9IjE2IiByeD0iMiIvPjxwYXRoIGQ9Im0yMiA3LTEwIDZMMiA3Ii8%2BPC9zdmc%2B" alt="Email: Hzemi.Yassine@outlook.com"></a>
</p>

## About me

I'm an AI and data engineer in Tunis, working at **Qualipro**. I design and ship LLM-powered features end to end: generators that turn a plain-language request into structured content, agents that answer questions on live business data, and the data pipelines and safeguards around them.

I hold an engineering degree in Computer Engineering, specialising in Data Science and AI. Before moving into AI, I built web and backend applications in Java, Angular, Node.js and Spring Boot.

- **Working on:** LLM agents with tool use and MCP, structured outputs, RAG, and evaluation suites for agent skills
- **Comfortable across:** .NET, Python, Angular, SQL Server, PostgreSQL and Power BI
- **Languages:** Arabic (native), French and English (professional)

## What I've been building

Most of this work lives in private repositories, so each card explains what the project does and how it's built.

<p>
  <img src="assets/card-ai-generator.svg" width="400" alt="AI Form and Document Generator. A multi-agent generation service that turns a plain-language request into a form, audit checklist, document or action plan, using only the components the user's account allows and validating every answer against a JSON schema built for the request. A small model routes, a large one generates, and output streams in live with prompt caching. Stack: .NET 10, C#, Claude API, structured outputs, SSE.">
  <img src="assets/card-data-agent.svg" width="400" alt="Chat-with-Your-Data Agent. Agentic RAG over live business data: answers plain-language questions and builds dashboards, with a tool-calling agent loop that fetches data through MCP servers using the user's own permissions. Stack: .NET, Claude Messages API, MCP, tool use, streaming.">
  <img src="assets/card-data-matching-api.svg" width="400" alt="AI Data Matching API. Syncs records between two independent systems and maps each drop-down value to the target's vocabulary through exact, fuzzy and cached matches, then an LLM whose answer a second LLM pass must confirm. Caching made repeat syncs 5x faster; personal data is stripped before any LLM call. Stack: ASP.NET Core, SQL Server, Claude API, background workers.">
  <img src="assets/card-email-triage.svg" width="400" alt="AI Email Triage. Reads Outlook mailboxes through Microsoft Graph, summarises, classifies and prioritises every email, and uses confidence thresholds to automate, send to a person, or ask for missing details. Stack: Flask, SQLAlchemy, htmx, Alpine.js, MSAL, pytest.">
  <img src="assets/card-ai-data-platform.svg" width="400" alt="AI Data Quality Platform. Internship project, 2026: AI agents profile data, flag missing values and remove duplicates; a LangChain chatbot turns questions into SQL on PostgreSQL; results feed Power BI dashboards. Stack: Python, LangChain, PostgreSQL, Power BI, RAG.">
  <img src="assets/card-data-migration.svg" width="400" alt="Data Migration Assistant. Rule-based cleansing of sensitive personal data: audits a legacy export, turns business decisions into declarative transformation rules with previews, and generates import-ready files with a change log, processed entirely on-premise. Stack: Python, openpyxl, calamine.">
</p>

<details>
<summary><b>Smaller things I've built along the way</b></summary>
<br>

- **Clarifying-question agent.** Before generating, asks only the questions whose answer changes the result, refuses off-topic requests and prompt injection, and validates what end users submit.
- **LLM translation layer.** Translates user-written text when it's saved and caches every translation, so a text is only translated once.
- **Streaming AI interfaces in Angular.** Front-end components in an Nx monorepo that render LLM output while it's being generated.
- **Agent skills with evaluation suites.** Reusable skills for Claude agents, each with graded test cases that check the agent's answers.
- **Product videos as code.** Walkthrough videos written in React with Remotion, so text and timing can be changed and re-rendered.

</details>

## How I build LLM features

- **Structured outputs, not free text.** Every generation follows a JSON schema built for the request, so the application can render and validate it safely.
- **The right model for each step.** A fast model routes and classifies, a stronger model generates, and prompt caching keeps long system prompts cheap.
- **Streaming by default.** Responses are parsed as they arrive, so users watch the result being built instead of waiting.
- **Tools with real permissions.** Agents reach data through MCP tools that run with the signed-in user's rights, never a super-user account.
- **People where it matters.** Confidence thresholds decide what is automated and what goes to a person for validation.
- **Privacy by design.** Personal data is removed or replaced before a prompt leaves the system.
- **Tested like any other code.** Unit tests, a mock model for repeatable runs, and Playwright end-to-end scenarios that include prompt injection and malformed input.

## Toolbox

| Area | Tools |
|---|---|
| **AI and LLMs** | ![Claude](https://img.shields.io/badge/Claude_API-143A75?style=flat-square&logo=claude&logoColor=D9A93F) ![Anthropic](https://img.shields.io/badge/Anthropic_SDK-143A75?style=flat-square&logo=anthropic&logoColor=D9A93F) ![LangChain](https://img.shields.io/badge/LangChain-143A75?style=flat-square&logo=langchain&logoColor=D9A93F) ![MCP](https://img.shields.io/badge/MCP-143A75?style=flat-square&logo=modelcontextprotocol&logoColor=D9A93F) ![RAG](https://img.shields.io/badge/RAG-143A75?style=flat-square) ![Agents](https://img.shields.io/badge/AI_agents_and_tool_use-143A75?style=flat-square) |
| **Data and BI** | ![Python](https://img.shields.io/badge/Python-143A75?style=flat-square&logo=python&logoColor=D9A93F) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-143A75?style=flat-square&logo=postgresql&logoColor=D9A93F) ![SQL Server](https://img.shields.io/badge/SQL_Server-143A75?style=flat-square) ![MySQL](https://img.shields.io/badge/MySQL-143A75?style=flat-square&logo=mysql&logoColor=D9A93F) ![Power BI](https://img.shields.io/badge/Power_BI-143A75?style=flat-square) ![Talend](https://img.shields.io/badge/Talend-143A75?style=flat-square&logo=talend&logoColor=D9A93F) ![R](https://img.shields.io/badge/R-143A75?style=flat-square&logo=r&logoColor=D9A93F) |
| **Backend** | ![.NET](https://img.shields.io/badge/.NET-143A75?style=flat-square&logo=dotnet&logoColor=D9A93F) ![C#](https://img.shields.io/badge/C%23-143A75?style=flat-square) ![Flask](https://img.shields.io/badge/Flask-143A75?style=flat-square&logo=flask&logoColor=D9A93F) ![Spring Boot](https://img.shields.io/badge/Spring_Boot-143A75?style=flat-square&logo=springboot&logoColor=D9A93F) ![Node.js](https://img.shields.io/badge/Node.js-143A75?style=flat-square&logo=nodedotjs&logoColor=D9A93F) ![Express](https://img.shields.io/badge/Express-143A75?style=flat-square&logo=express&logoColor=D9A93F) ![Java](https://img.shields.io/badge/Java-143A75?style=flat-square&logo=openjdk&logoColor=D9A93F) ![PHP](https://img.shields.io/badge/PHP-143A75?style=flat-square&logo=php&logoColor=D9A93F) ![Go](https://img.shields.io/badge/Go-143A75?style=flat-square&logo=go&logoColor=D9A93F) |
| **Frontend** | ![Angular](https://img.shields.io/badge/Angular-143A75?style=flat-square&logo=angular&logoColor=D9A93F) ![TypeScript](https://img.shields.io/badge/TypeScript-143A75?style=flat-square&logo=typescript&logoColor=D9A93F) ![htmx](https://img.shields.io/badge/htmx-143A75?style=flat-square&logo=htmx&logoColor=D9A93F) ![Alpine.js](https://img.shields.io/badge/Alpine.js-143A75?style=flat-square&logo=alpinedotjs&logoColor=D9A93F) ![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-143A75?style=flat-square&logo=tailwindcss&logoColor=D9A93F) ![React](https://img.shields.io/badge/React_(Remotion)-143A75?style=flat-square&logo=react&logoColor=D9A93F) |
| **Tooling** | ![Git](https://img.shields.io/badge/Git-143A75?style=flat-square&logo=git&logoColor=D9A93F) ![GitLab CI](https://img.shields.io/badge/GitLab_CI-143A75?style=flat-square&logo=gitlab&logoColor=D9A93F) ![Docker](https://img.shields.io/badge/Docker-143A75?style=flat-square&logo=docker&logoColor=D9A93F) ![Nx](https://img.shields.io/badge/Nx-143A75?style=flat-square&logo=nx&logoColor=D9A93F) ![Playwright](https://img.shields.io/badge/Playwright-143A75?style=flat-square) ![Microsoft Graph](https://img.shields.io/badge/Microsoft_Graph-143A75?style=flat-square) ![IIS](https://img.shields.io/badge/IIS-143A75?style=flat-square) |

## Experience

**Technical Operational Excellence Specialist**, Qualipro by Imagine Human, Tunis<br>
<sub>Oct 2026 to now</sub>
- Design and ship LLM features from prototype to deployment: generation agents, a chat-with-your-data assistant, an AI data-matching API and email triage.

**AI Engineer (intern)**, Qualipro by Imagine Human, Tunis<br>
<sub>Mar 2026 to Jul 2026</sub>
- Built an AI-driven data management platform: agents that clean data and flag quality issues, a chatbot that answers natural-language questions on the databases, and automated Power BI reporting with LangChain and PostgreSQL.

**Backend Developer (intern)**, Office National des Postes, Tunis<br>
<sub>Jan 2024 to Mar 2024</sub>
- Built the REST API of a medical-practice management system with Spring Boot, then modelled and tuned its PostgreSQL database.

**Final-year project**, Bestway IT, Tunis<br>
<sub>Feb 2023 to Jun 2023</sub>
- Designed and built a system that monitors and controls IBM FileNet ECM platforms, with Java, Angular and Node.js.

**Web Developer (intern)**, Agence Tunisienne d'Internet (ATI), Tunis<br>
<sub>Jul 2022 to Aug 2022</sub>
- Redesigned the registre.tn portal and the whois.tn page of the .tn domain registry.

**Web Developer (observation internship)**, Elite Business, Tunis<br>
<sub>Jul 2021 to Aug 2021</sub>

## Education

- **Engineering degree, Computer Engineering (Data Science and AI)**, Ecole Centrale Polytechnique Privée de Tunis, 2023 to 2026
- **Bachelor's degree, Software Engineering and Information Systems**, Ecole Centrale Polytechnique Privée de Tunis, 2020 to 2023

## Certifications

- Data Scientist Associate
- AI Engineer for Data Scientists Associate
- IBM Developer Skills Network: R for Data Science, Data Visualization with R, Machine Learning with R
- Piscine Go and 21st Century Skills, Honoris United Universities

## Earlier projects on GitHub

| Project | What it does | Built with |
|---|---|---|
| [ApplicationWebPFE](https://github.com/Yassine-Hzemi/ApplicationWebPFE) | Web dashboard that monitors and controls IBM FileNet ECM servers (final-year project) | Angular, Node.js, Express, MySQL |
| [AppLogicielPFE](https://github.com/Yassine-Hzemi/AppLogicielPFE) | Collector that reads FileNet object stores and storage areas and feeds the dashboard | Java, FileNet Content Engine API, JDBC |
| [Systeme-d-authentification-et-de-chiffrement](https://github.com/Yassine-Hzemi/Systeme-d-authentification-et-de-chiffrement) | Sign-up and login with password rules, SHA-256 hashing, a dictionary-attack demo and Caesar cipher | Python, Matplotlib |
| [Tunisian-Insurance-Mobile-App](https://github.com/Yassine-Hzemi/Tunisian-Insurance-Mobile-App) | Android app to manage insurance clients and contracts | Java, Android, SQLite |
| [Projet-Banque-ERP](https://github.com/Yassine-Hzemi/Projet-Banque-ERP) | Banking web app with login, balance, deposits and withdrawals | PHP, MySQL |
| [piscine-go-honoris](https://github.com/Yassine-Hzemi/piscine-go-honoris) | About 130 Go and shell exercises from the Honoris piscine bootcamp: strings, recursion, linked lists, binary trees | Go, Shell |
| [bibliotheque-Virtuelle-JAVA](https://github.com/Yassine-Hzemi/bibliotheque-Virtuelle-JAVA) | Object-oriented model of a virtual library of books, CDs and DVDs | Java |
| [Techniques-d-indexation-et-recherche-multimedia](https://github.com/Yassine-Hzemi/Techniques-d-indexation-et-recherche-multimedia) | Text indexing: tokenisation, stop-word removal and bag-of-words | MATLAB |
| [Securite-Informatique](https://github.com/Yassine-Hzemi/Securite-Informatique) | Vigenère cipher encryption and decryption | C |

<br>

<sub>Happy to talk about AI agents, data platforms and LLM evaluation. LinkedIn is the quickest way to reach me.</sub>
