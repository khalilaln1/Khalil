<a href="mailto:khalilalouanekp@gmail.com"><img src="banner.svg" alt="Developer record: Khalil Alouane, ServiceNow Developer, CSA and CAD certified, Marrakech, available now, remote or on site" width="100%"></a>

**[LinkedIn](https://www.linkedin.com/in/khalilalouane)** | **[Email me](mailto:khalilalouanekp@gmail.com)** | **[See my app](https://github.com/khalilaln1/equipment-hub)** | **[Try it free](https://onlyflows.tech/content/ai-equipment-assistant-gemini-in-a-scoped-app)**

## The human behind the record

I'm Khalil, a computer engineer from Marrakech, and I build applications on ServiceNow.

Before that, I helped build an HR system that calculates the wages of 70 people. A mistake in my code meant someone was paid wrong at the end of the month. That changed the way I work: I test before I deliver, and I think about the person on the other side of the screen.

Now I'm looking for a team that needs someone to listen to a problem, build the solution and stand behind it.

## Looking for someone?

<a href="mailto:khalilalouanekp@gmail.com"><img src="hire.svg" alt="A flow in the style of Flow Designer. Trigger: you are looking for someone. If certified CSA and CAD, and builds apps, flows and REST APIs, and tests before delivery, and speaks English and French, and is available now. Then look up the record: Khalil Alouane. Then send me a message. Else, message me anyway." width="100%"></a>

**Run step 3:** [send me an email](mailto:khalilalouanekp@gmail.com) or [write to me on LinkedIn](https://www.linkedin.com/in/khalilalouane)

## Equipment Hub

Someone needs a laptop. They ask, they get it, they bring it back, and nobody has to chase it in a spreadsheet. I built this scoped application on my own instance, from an empty page to version 1.0.1.

<a href="https://github.com/khalilaln1/equipment-hub"><img src="flow.svg" alt="Equipment Hub in five steps: request, check, loan, return, notify. Built with 6 Business Rules, 4 Script Includes, 17 ACLs, 2 flows and 1 REST API" width="100%"></a>

- **Rules nobody can skip.** Data Policies protect the forms, the imports and the API calls.
- **Everyone sees only what they should.** 3 roles, with access down to a single row or field.
- **Open to other systems.** A Scripted REST API, tested from Postman with its own integration user.
- **It understands people.** Write "I need a laptop, urgent" and the AI assistant prepares the request. Nothing is created until you confirm.

A ServiceNow Certified Technical Architect commented on my LinkedIn post about it, and I promised to share the app. So I did: **[it's free on OnlyFlows](https://onlyflows.tech/content/ai-equipment-assistant-gemini-in-a-scoped-app)**.

**[Open the Equipment Hub repository](https://github.com/khalilaln1/equipment-hub)**: the life of one laptop, step by step, with the full code behind it.

## The bug that taught me the most

| Problem | State: resolved |
|---|---|
| **What I saw** | My API answered `201 Created`, but nothing was created |
| **Why** | A Data Policy refused the record in silence, and my script never checked the result |
| **The fix** | The script checks every insert, and the caller gets a `400` with the exact reason |
| **What I keep** | A success message is a promise. I check it before I send it |

## Activity

| When | What happened |
|---|---|
| **Dec&nbsp;2026** | Passed the **Certified Application Developer (CAD)** |
| **Oct&nbsp;2026** | Started Equipment Hub |
| **2026** | Passed the **Certified System Administrator (CSA)**, plus the Flow Designer and IntegrationHub micro-certifications |
| **Mar&nbsp;2026** | Started building on ServiceNow |
| **Mar&nbsp;2025** | Joined **RM Prestation**: wages and attendance for 70 employees, inventory, SQL dashboards |
| **Dec&nbsp;2023** | Joined **KickPlayer**, an American startup: backend and AI for a football app on the App Store and Google Play |
| **2023** | Engineering degree in Computer Science, MIAGE track, EMSI Marrakech |

## Toolbox

**ServiceNow:** Business Rules, Script Includes, Client Scripts, GlideRecord, GlideAjax, UI Policies, ACLs, Service Catalog, Update Sets

**Automation and integration:** Flow Designer, Scripted REST API, RESTMessageV2, Import Sets, Transform Maps

**ITSM:** incidents, problems, changes, requests, SLAs, dashboards

**Beyond ServiceNow:** JavaScript, Python, FastAPI, SQL, PostgreSQL, Docker, Git

I also build things out of curiosity: **[an AI that watches football training videos](https://github.com/khalilaln1/Football-Ai-Analysis)**, **[a bot that lets you talk to your database](https://github.com/khalilaln1/querigram)** and **[a travel planner API](https://github.com/khalilaln1/Ai-Agent-Traveling-Planner)**.

Want to see it for yourself? Give me twenty minutes and I'll show you Equipment Hub live: **[khalilalouanekp@gmail.com](mailto:khalilalouanekp@gmail.com)**

<details>
<summary><b>En français</b></summary>
<br>

Je suis Khalil, ingénieur informatique à Marrakech et développeur ServiceNow certifié **CSA** et **CAD**.

J'ai créé Equipment Hub, une application qui gère le matériel d'une entreprise, de la demande au retour : règles métier, droits d'accès, flows, API REST et assistant IA. Avant, j'ai participé à un système RH qui calcule la paie de 70 personnes. J'y ai appris à tester avant de livrer.

Je suis disponible immédiatement, à distance ou sur site. **[Écrivez-moi](mailto:khalilalouanekp@gmail.com)**, je vous montre l'application en vingt minutes.

</details>
