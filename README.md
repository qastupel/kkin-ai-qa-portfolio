# QA Portfolio: Web Application Testing for KernelKin (kkin.ai)
## 1. Project Description
* **Test Object:** Web application kkin.ai
* **Application Type:** SaaS / AI-driven web platform.
* **Business Logic (based on exploratory analysis):** The platform is designed for creating, storing, and organizing personal and family memories (digital heritage), as well as interacting with personal AI agents based on the uploaded context.
* **Testing Context and Features:**
Testing is conducted using the Black-Box Testing method in the complete absence of project documentation and technical specifications. System requirements were reverse-engineered based on user scenarios (Reverse Engineering) and general quality standards for web applications (UI/UX, security, performance).
## 2. Testing Goals and Objectives
* **Main Goal:** Evaluate the current quality of the product, verify the functionality of critical user scenarios (Critical Path), and identify defects affecting user experience and system stability.
* **Key Objectives:**
1. **System Decomposition:** Study the application structure and create a functionality map (Mind Map).
2. **Test Design:** Develop test documentation (checklists and test cases) covering positive and negative scenarios.
3. **Functional Verification:** Test registration/authorization modules, onboarding, media content uploading, and AI interaction.
4. **UI/UX and Cross-Browser Testing:** Evaluate layout correctness and interface responsiveness across various screen resolutions (Desktop / Mobile).
5. **Basic Non-Functional Analysis:** Conduct a preliminary performance audit (loading speed) and basic security checks (field validation, session management).
6. **Defect Documentation:** Record all identified discrepancies as structured bug reports and generate a final testing report.
## 3. Repository Structure and Artifacts List
This repository contains all artifacts created during the manual testing of the project:
| Folder / File | Description of Artifact |	Status |
| --- | --- | --- |
|[README.md](README.md)|	General project description, testing goals, and repository navigation.|	✅ Ready|
| [MindMap](/MindMap/MindMap.png)	| Application mind map (MindMap.png / .xmind) reflecting module decomposition and user paths.	| ✅ Ready |
| [TestDesign](/TestDocumentation/CheckList_TestCase.xlsx/)	| Checklists for smoke and regression testing, as well as detailed test cases in .xlsx formats. ([Open in Google Sheets](https://docs.google.com/spreadsheets/d/1tEOSVaFmJbC1gy3aZ7HHkyiKt-3L6kc9/edit?usp=share_link&ouid=109465550363910390973&rtpof=true&sd=true)) |	✅ Ready |
| [BugReports](/BugReports/) |	Registry of found defects and detailed bug reports (Summary, STR, ER/AR, Severity/Priority, console logs, and screenshots). |	✅ Ready |
| [NonFunctional](/NonFunctional/) |	Performance measurement results (Google Lighthouse reports) and a basic security check checklist.	| ⛔ Blocked (by BUG-005) |
| [TestReport](/TestReport/) |	Final Test Summary Report with metrics, bug statistics, and general product quality conclusions.	| ⛔ Blocked (by BUG-005) |
## 4. Test Environment
* **OS:** macOS 27.0.1 (26A434)
* **Browsers:** Google Chrome 157.0.8103.38 (primary), Safari 27.0.1
* **Tools:** Chrome DevTools (Network, Console, Device Toolbar), Figma, Jira (`KernelKin QA`), XMind, screenshot tools (FireShot).
## 5. Test Execution Status & Defect Summary
Testing execution was completed for the publicly accessible modules (**Landing Page** and **Authorization & Registration**) and subsequently halted at the **Dashboard & Kernels** module due to a critical server-side blocker (`BUG-005`).

### Module Execution Summary
| Module | Execution Status | Notes |
| :--- | :--- | :--- |
| **Landing Page** | ✅ Completed | Smoke, UI/UX, and localization checks executed (`BUG-001` logged). |
| **Authorization & Registration** | ✅ Completed | Registration, Google OAuth, Magic Link, Sign In, and negative validation checks executed (`BUG-002`, `BUG-003`, `BUG-004` logged). |
| **Dashboard & Kernels** | ⛔ Blocked | Blocked by `BUG-005` (unreachable authentication backend host prevents login). |
| **AI Chat / Media Upload / Settings** | ⛔ Blocked | Dependent on authenticated user session (blocked by `BUG-005`). |

### Found Defects Registry
| Bug ID | Jira Key | Module | Summary | Priority |
| :--- | :--- | :--- | :--- | :--- |
| [BUG-001](./BugReports/BUG-001_landing-i18n-translate-500-error.md) | `KQ-1` | Landing Page / i18n | `POST /api/i18n/translate` returns `500 Internal Server Error` and `403` warnings on language switch / page load | High |
| [BUG-002](./BugReports/BUG-002_auth-missing-email-prompt-and-locale-reset.md) | `KQ-2` | Authorization & Registration | Missing post-submit email check prompt and untranslated English-only flow after confirmation link | Medium |
| [BUG-003](./BugReports/BUG-003_auth-magic-link-modal-copy-and-locale.md) | `KQ-3` | Authorization & Registration | Magic Link modal displays hardcoded desktop-inaccurate English copy (`"Open the link on this phone."`) mixed with Russian UI | Lowest |
| [BUG-004](./BugReports/BUG-004_auth-signin-password-placeholder-copy.md) | `KQ-4` | Authorization & Registration | Password field displays `"Create password"` instead of sign-in prompt in Sign In modal | Low |
| [BUG-005](./BugReports/BUG-005_auth-supabase-host-unreachable-blocker.md) | `KQ-5` | Auth / Backend | Authentication completely blocked due to unreachable Supabase host (`uipeqdxdkdeiewmnblbi.supabase.co`) and `500` errors on `/api/analytics/events` | Highest (Blocker) |

<img width="1719" height="1018" alt="kernell" src="https://github.com/user-attachments/assets/da793226-054f-4ff1-b5cb-5eb033a7563f" />

