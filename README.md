# Raj Sodha

**Senior QA Engineer** · Web, Mobile & Payment Systems · REST API & SQL Server Validation · Release QA

[Portfolio](https://sodharaj369.github.io/) · [Résumé](https://sodharaj369.github.io/resume.html) · [LinkedIn](https://www.linkedin.com/in/sodharaj369/) · [Email](mailto:sodharaj369@gmail.com)

---

## About

I'm a Senior QA Engineer with **6+ years of experience** in manual web and mobile testing, REST API validation, SQL Server reconciliation, and release sign-off. Most bugs I catch sit between layers: an API returning `200` while writing duplicate rows, or a mobile client showing success while a stale token breaks notifications.

Based in **Ahmedabad, Gujarat, India**.

## What I'm doing now

- Working as a Dedicated Senior Test Consultant for **ParentPay Group** (through **Waytoweb Solutions**), testing UK EdTech payment flows, third-party integrations, data sync, and production releases.
- Debugging cross-layer issues by correlating UI behavior, Postman/Swagger responses, SQL Server records, and Azure Application Insights telemetry.
- Building targeted, AI-assisted QA utilities (`POSStressTest`, `HospPostDeployChecks`) for mobile migration checks and post-deploy smoke runs.

## Experience

| Role | Company | Dates | Scope |
|---|---|---|---|
| **Dedicated Senior Test Consultant** | **ParentPay Group** *(via Waytoweb Solutions, UK Remote)* | Jun 2023 – Present | End-to-end payments, refunds, retries, third-party integrations, record matching & duplicate handling, FCM token/notification RCA, SQL Server validation, and BrowserStack testing. |
| **Senior QA Executive** | **Waytoweb Solutions** *(Ahmedabad)* | Feb 2022 – Present | Azure DevOps release sign-off, junior QA mentoring, enterprise booking Domain SME (**Shell, Intel, Jaguar Land Rover**, European universities), and sole QA across client builds including **Fatoora** (e-invoicing with PayPal & Moyasar), **Smartguy** (POS & inventory), **Suixan** (crypto & KYC), **Bullspree** (wallet gaming), **Mykarrier**, and **Onedigiflow**. |
| **QA Executive** | **Safal Infotech Pvt. Ltd.** *(Ahmedabad)* | Jan 2020 – Feb 2022 | Web/mobile functional and regression testing, defect lifecycle management, supporting junior QAs, and leading QA for Request Quote & E-Sign modules (UK clients). |

## Testing & Tooling Stack

| Area | Tools & Practices |
|---|---|
| **Core QA** | Manual Web & Mobile Testing (Android / iOS), Regression, Smoke & Sanity, Exploratory & Risk-Based Testing, Release Sign-Off |
| **API & Backend** | Postman, Swagger, REST API Validation, SQL Server Reconciliation, Data Sync & Duplicate Handling |
| **Cloud & Delivery** | Azure DevOps, Azure Application Insights, BrowserStack, Jira, Git, GitHub Actions, Agile Scrum, JMeter |
| **Automation Projects** | Playwright, Appium v2, WebdriverIO v8, Node.js, TypeScript |

## Featured QA Work & Tools

- **[POSStressTest](https://github.com/sodharaj369/POSStressTest)** (`Node.js` · `Appium v2` · `WebdriverIO v8`)
  Mobile QA tool I designed, built with AI assistance, and verified during the Xamarin-to-.NET MAUI migration. Runs repeatable Android POS order flows at normal and rapid pace with automatic ADB reconnection.
- **[qa-release-validation-sample](https://github.com/sodharaj369/qa-release-validation-sample)** ([CI report](https://github.com/sodharaj369/qa-release-validation-sample/actions) · [release summary](https://github.com/sodharaj369/qa-release-validation-sample/blob/main/RELEASE_READINESS_SUMMARY.md)) (`API` · `SQLite` · `GitHub Actions`)
  Public test sample showing a checkout `504` timeout/retry bug where UI and API look clean while SQL reconciliation catches duplicate ledger debits (`£90.00` vs `£45.00`), gating a NO-GO release decision in CI.
- **HospPostDeployChecks** *(private repo)* (`Playwright` · `Node.js`)
  7-phase post-deployment validation suite covering login, booking create/modify/repeat, management reports, and CSV/Excel exports with slot-conflict retry and HTML/Excel audit reports.
- **[LinkChecker](https://github.com/sodharaj369/LinkChecker)** (`JavaScript` · `Node.js`)
  Utility that reads URLs from `urls.xlsx`, checks page accessibility, and captures screenshots via a double-click `LinkChecker.bat` launcher.
- **[QAMate](https://github.com/sodharaj369/QAMate)** (`TypeScript`)
  Open-source AI QA assistant built around *"Ask first. Think second. Generate last."* to review edge cases before generating test code.
- **[agent-skills](https://github.com/sodharaj369/agent-skills)** (`PowerShell`)
  Installable multi-skill Git catalog compatible with `npx skills`, Claude Code, VS Code Copilot, Cursor, Codex, and Antigravity.

**Other side projects:** [Ramos](https://github.com/sodharaj369/Ramos) (client-side Manifest V3 Chrome extension for Google Maps lead extraction & spreadsheet export) · [Sales-Intel](https://github.com/sodharaj369/Sales-Intel) (internal TanStack Start + Supabase web app for lead deduplication, CSV import/export & email checks)

## Education & Certification

- **B.Tech, Computer Science & Engineering**, Nirma University (2017–2020)
- **Diploma, Computer Engineering**, L.J. Polytechnic (2014–2017)
- **Google Project Management Professional Certificate**

---

<sub>Most of my daily testing work runs inside private Azure DevOps and client environments, so this profile highlights public QA tools and reproducible test samples.</sub>
