<img src="assets/banner.svg" width="100%" alt="Yassine Hzemi, AI & Data Engineer. I design agentic and multi-agent systems, RAG pipelines and data platforms that turn requests into finished work. Based in Tunis, Tunisia.">

<p>
  <a href="https://www.linkedin.com/in/yassine-hzemi/"><img src="https://img.shields.io/badge/LinkedIn-yassine--hzemi-19F2D0?style=for-the-badge&labelColor=0A0C0F&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0iIzE5RjJEMCI%2BPHBhdGggZD0iTTQgOWgzLjV2MTFINHpNNS43NSAzLjVhMiAyIDAgMSAxIDAgNCAyIDIgMCAwIDEgMC00ek05LjUgOWgzLjR2MS42Yy41LS45IDEuNy0xLjkgMy42LTEuOSAzLjYgMCA0LjMgMi4zIDQuMyA1LjRWMjBoLTMuNXYtNS4yYzAtMS4zIDAtMi45LTEuOC0yLjlzLTIuMSAxLjQtMi4xIDIuOFYyMEg5LjV6Ii8%2BPC9zdmc%2B" alt="LinkedIn: yassine-hzemi"></a>
  <a href="mailto:Hzemi.Yassine@outlook.com"><img src="https://img.shields.io/badge/Email-Hzemi.Yassine@outlook.com-19F2D0?style=for-the-badge&labelColor=0A0C0F&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSIjMTlGMkQwIiBzdHJva2Utd2lkdGg9IjIiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCI%2BPHJlY3QgeD0iMiIgeT0iNCIgd2lkdGg9IjIwIiBoZWlnaHQ9IjE2IiByeD0iMiIvPjxwYXRoIGQ9Im0yMiA3LTEwIDZMMiA3Ii8%2BPC9zdmc%2B" alt="Email: Hzemi.Yassine@outlook.com"></a>
</p>

## About me

I'm an AI and data engineer in Tunis, currently working at **Qualipro** as a Technical Operational Excellence Specialist, where I take agentic systems from prototype to production. I design and build agentic AI: multi-agent systems where specialised agents plan, retrieve, call tools and check each other's work; RAG pipelines that ground answers in live business data; and the data platforms and safeguards around them.

I hold an engineering degree in Computer Engineering, specialising in Data Science and AI. Before moving into AI, I built web and backend applications in Java, Angular, Node.js and Spring Boot.

- **Working on:** agentic and multi-agent systems, agentic RAG, tool use through MCP, structured outputs and LLM evaluation
- **Comfortable across:** .NET, Python, Angular, SQL Server, PostgreSQL and Power BI
- **Languages:** Arabic (native), French and English (professional)

## What I've been building

Most of this work lives in private repositories, so each card explains what the project does and how it's built.

<p>
  <img src="assets/card-ai-generator.svg" width="400" alt="AI Form & Document Generator. Multi-agent generation service. Turns a plain-language request into a ready-to-use form, audit checklist, document or action plan. It only uses components the user's account allows, and every answer is validated against a JSON schema built for that request. A small model routes, a large one generates, and output streams in live with prompt caching. Stack: .NET 10, C#, Claude API, structured outputs, SSE.">
  <img src="assets/card-data-agent.svg" width="400" alt="Chat-with-Your-Data Agent. Agentic RAG over live business data. Answers questions on business data in plain language and builds dashboards from the results. A tool-calling agent loop fetches data through MCP servers, asks when a request is unclear, then edits, refreshes or exports dashboards on demand. Every tool runs with the user's own permissions, so the agent never sees more than they can. Stack: .NET, LLM tool calling, MCP, streaming.">
  <img src="assets/card-data-matching-api.svg" width="400" alt="AI Data Matching API. Sync between two independent systems. Moves records from one system to another and maps each drop-down value to the target's own vocabulary. Exact, fuzzy and cached matches come first; only then is an LLM asked, and a second, independent LLM pass has to confirm its answer. Caching confirmed matches made repeat syncs 5x faster. Personal data is stripped before any LLM call.. Stack: ASP.NET Core, SQL Server, LLM APIs, background workers.">
  <img src="assets/card-email-triage.svg" width="400" alt="AI Email Triage. LLM classification, human in the loop. Reads shared Outlook mailboxes through Microsoft Graph and summarises, classifies and prioritises every email. Confidence thresholds decide if a mail is handled automatically, checked by a person, or answered with a request for missing details. SLA-based priorities, a five-step case workflow and audit logs. Stack: Flask, SQLAlchemy, htmx, Alpine.js, MSAL, pytest.">
  <img src="assets/card-ai-data-platform.svg" width="400" alt="AI Data Quality Platform. AI engineering internship, 2026. AI agents profile incoming data, flag missing values and remove duplicates. A LangChain chatbot turns plain-language questions into SQL on PostgreSQL so non-technical users can explore the data, and the results feed Power BI dashboards. Cleaning, quality checks and reporting, fully automated. Stack: Python, LangChain, PostgreSQL, Power BI, RAG.">
  <img src="assets/card-data-migration.svg" width="400" alt="Data Migration Assistant. Rule-based cleansing of personal data. Audits a legacy export and turns each business decision into a declarative transformation rule with a before-and-after preview. It generates import-ready files with a log of every change, then re-audits the output to catch side effects. Thousands of fixes applied automatically per migration, processed entirely on-premise. Stack: Python, openpyxl, calamine, local web UI.">
</p>

<details>
<summary><b>Smaller things I've built along the way</b></summary>
<br>

- **Clarifying-question agent.** Before generating, asks only the questions whose answer changes the result, refuses off-topic requests and prompt injection, and validates what end users submit.
- **LLM translation layer.** Translates user-written text when it's saved and caches every translation, so a text is only translated once.
- **Streaming AI interfaces in Angular.** Front-end components in an Nx monorepo that render LLM output while it's being generated.
- **Agent skills with evaluation suites.** Reusable skills for LLM agents, each with graded test cases that check the agent's answers.
- **Product videos as code.** Walkthrough videos written in React with Remotion, so text and timing can be changed and re-rendered.

</details>

## How I build agentic systems

- **Agents with clear roles.** A planner breaks the request down, specialised agents retrieve, call tools or generate, and a verifier checks the result before anything is returned.
- **Retrieval grounded in real data.** RAG pulls context from live sources and vector search, so answers rest on the actual data rather than the model's memory.
- **Structured outputs, not free text.** Every generation follows a JSON schema built for the request, so the application can render and validate it safely.
- **The right model for each step.** A fast model routes and classifies, a stronger model generates, and prompt caching keeps long system prompts cheap.
- **Tools with real permissions.** Agents reach data through MCP tools that run with the signed-in user's rights, never a super-user account.
- **People where it matters.** Confidence thresholds decide what is automated and what goes to a person for validation.
- **Privacy by design.** Personal data is removed or replaced before a prompt leaves the system.
- **Tested like any other code.** Unit tests, a mock model for repeatable runs, and Playwright end-to-end scenarios that include prompt injection and malformed input.

## Toolbox

| Area | Tools |
|---|---|
| **AI and LLMs** | ![Multi-agent systems](https://img.shields.io/badge/Multi--agent_systems-11151A?style=flat-square) ![Agentic RAG](https://img.shields.io/badge/Agentic_RAG-11151A?style=flat-square) ![LangChain](https://img.shields.io/badge/LangChain-11151A?style=flat-square&logo=langchain&logoColor=19F2D0) ![MCP](https://img.shields.io/badge/MCP-11151A?style=flat-square&logo=modelcontextprotocol&logoColor=19F2D0) ![Claude API](https://img.shields.io/badge/Claude_API-11151A?style=flat-square&logo=claude&logoColor=19F2D0) ![Structured outputs](https://img.shields.io/badge/Structured_outputs-11151A?style=flat-square) ![LLM evaluation](https://img.shields.io/badge/LLM_evaluation-11151A?style=flat-square) |
| **Data and BI** | ![Python](https://img.shields.io/badge/Python-11151A?style=flat-square&logo=python&logoColor=19F2D0) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-11151A?style=flat-square&logo=postgresql&logoColor=19F2D0) ![SQL Server](https://img.shields.io/badge/SQL_Server-11151A?style=flat-square) ![MySQL](https://img.shields.io/badge/MySQL-11151A?style=flat-square&logo=mysql&logoColor=19F2D0) ![Power BI](https://img.shields.io/badge/Power_BI-11151A?style=flat-square) ![Talend](https://img.shields.io/badge/Talend-11151A?style=flat-square&logo=talend&logoColor=19F2D0) ![R](https://img.shields.io/badge/R-11151A?style=flat-square&logo=r&logoColor=19F2D0) |
| **Backend** | ![.NET](https://img.shields.io/badge/.NET-11151A?style=flat-square&logo=dotnet&logoColor=19F2D0) ![C#](https://img.shields.io/badge/C%23-11151A?style=flat-square) ![Flask](https://img.shields.io/badge/Flask-11151A?style=flat-square&logo=flask&logoColor=19F2D0) ![Spring Boot](https://img.shields.io/badge/Spring_Boot-11151A?style=flat-square&logo=springboot&logoColor=19F2D0) ![Node.js](https://img.shields.io/badge/Node.js-11151A?style=flat-square&logo=nodedotjs&logoColor=19F2D0) ![Express](https://img.shields.io/badge/Express-11151A?style=flat-square&logo=express&logoColor=19F2D0) ![Java](https://img.shields.io/badge/Java-11151A?style=flat-square&logo=openjdk&logoColor=19F2D0) ![PHP](https://img.shields.io/badge/PHP-11151A?style=flat-square&logo=php&logoColor=19F2D0) ![Go](https://img.shields.io/badge/Go-11151A?style=flat-square&logo=go&logoColor=19F2D0) |
| **Frontend** | ![Angular](https://img.shields.io/badge/Angular-11151A?style=flat-square&logo=angular&logoColor=19F2D0) ![TypeScript](https://img.shields.io/badge/TypeScript-11151A?style=flat-square&logo=typescript&logoColor=19F2D0) ![htmx](https://img.shields.io/badge/htmx-11151A?style=flat-square&logo=htmx&logoColor=19F2D0) ![Alpine.js](https://img.shields.io/badge/Alpine.js-11151A?style=flat-square&logo=alpinedotjs&logoColor=19F2D0) ![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-11151A?style=flat-square&logo=tailwindcss&logoColor=19F2D0) ![React (Remotion)](https://img.shields.io/badge/React_(Remotion)-11151A?style=flat-square&logo=react&logoColor=19F2D0) |
| **Tooling** | ![Git](https://img.shields.io/badge/Git-11151A?style=flat-square&logo=git&logoColor=19F2D0) ![GitLab CI](https://img.shields.io/badge/GitLab_CI-11151A?style=flat-square&logo=gitlab&logoColor=19F2D0) ![Docker](https://img.shields.io/badge/Docker-11151A?style=flat-square&logo=docker&logoColor=19F2D0) ![Nx](https://img.shields.io/badge/Nx-11151A?style=flat-square&logo=nx&logoColor=19F2D0) ![Playwright](https://img.shields.io/badge/Playwright-11151A?style=flat-square) ![Microsoft Graph](https://img.shields.io/badge/Microsoft_Graph-11151A?style=flat-square) ![IIS](https://img.shields.io/badge/IIS-11151A?style=flat-square) |

## Experience

**Technical Operational Excellence Specialist**, Qualipro by Imagine Human, Tunis<br>
<sub>Oct 2026 to now</sub>
- **Multi-agent generation service** (.NET 10, C#): turns a plain-language request into a ready-to-use form, audit checklist, document or action plan. A small model routes the request, a larger one generates JSON validated against a schema built for that request, and the result streams in over SSE with prompt caching.
- **Agentic RAG assistant** over live business data: answers questions in plain language and builds dashboards through a tool-calling agent loop on **MCP** servers, always with the signed-in user's own permissions.
- **AI integration and automation**: a data-matching API between two systems (ASP.NET Core, SQL Server) that tries exact, fuzzy and cached matches before the LLM, has a second pass confirm each answer and made repeat syncs 5x faster; plus Outlook email triage (Flask, Microsoft Graph) with human review below a confidence threshold.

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

<sub>Happy to talk about agentic systems, RAG and LLM evaluation. LinkedIn is the quickest way to reach me.</sub>
