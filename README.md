<div align="center">

# 🤖 UiPath Module 5: Config, Credentials & Email Notification

<p>
  <strong>A reusable, configuration-driven RPA workflow built with UiPath Studio</strong><br/>
  Zero hardcoded values • Secure credential handling • Strict validation • Dynamic email templating
</p>

![UiPath Studio](https://img.shields.io/badge/UiPath-Studio-FA4616?style=for-the-badge&logo=uipath&logoColor=white)
![VB.NET](https://img.shields.io/badge/Language-VB.NET-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![Status](https://img.shields.io/badge/Status-Completed-2EA44F?style=for-the-badge)
![Module](https://img.shields.io/badge/RPA%20Training-Module%205-0969DA?style=for-the-badge)

</div>

---

## 💡 Main Idea

In real-world RPA projects, hardcoding emails, run IDs, or passwords inside a workflow makes automation insecure and difficult to maintain.

This project demonstrates a **modular, production-style pattern** where:
- ⚙️ **External Config:** All runtime settings are loaded dynamically from `Config.xlsx`.
- 🔐 **Secure Credentials:** Sensitive credentials are retrieved from **Windows Credential Manager** instead of plain text.
- 🛡️ **Fail-Fast Validation:** Mandatory configuration keys are validated using **`Try Catch` & `Throw`**.
- 📧 **Dynamic Email Simulation:** Template placeholders (`{RUN_ID}`, `{TOTAL}`, `{SUCCESS}`, `{FAILED}`) are replaced at runtime to build clean notification messages.

---

## 🔄 Workflow Architecture

```mermaid
flowchart TD
    A[Start Workflow] --> B[Read Config.xlsx - Settings Sheet]
    B --> C[Load Key-Value Pairs into dictConfig]
    C --> D{Mandatory Keys Present?}
    D -- No --> E[Throw System.Exception<br/>'Mandatory config key missing: EmailTo']
    D -- Yes --> F[Get Secure Credentials<br/>Module5_SMTP_Cred]
    F --> G[Replace Template Placeholders<br/>RUN_ID, TOTAL, SUCCESS, FAILED]
    G --> H[Try Catch Block]
    H --> I[Try: Message Box + Info Log]
    H --> J[Catch: Log Warning with Exception]
    I --> K[Finally: Log Workflow Completion]
    J --> K
