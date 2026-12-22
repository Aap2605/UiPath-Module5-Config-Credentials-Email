# UiPath Module 5: Config, Credentials & Email Notification

## Main Idea
Build a reusable, hardcoded-free UiPath automation that loads runtime settings from `Config.xlsx`, retrieves credentials securely from Windows Credential Manager, validates mandatory keys using `Try Catch` and `Throw`, and generates dynamic email notifications using template placeholders.

## Project Overview

- **Workflow File:** `Main.xaml`
- **Config File:** `data/Config.xlsx.xlsx` (`Settings` sheet)
- **Packages Used:**
  - `UiPath.System.Activities`
  - `UiPath.Excel.Activities`
  - `UiPath.Credentials.Activities`

## Key Features Implemented

1. **External Configuration (`Config.xlsx`):**
   - Reads the `Settings` sheet into a `DataTable` (`dtConfig`) using `Read Range Workbook`.
   - Converts key-value pairs into a `Dictionary(Of String, Object)` (`dictConfig`) for modular, hardcoded-free execution.
2. **Mandatory Key Validation & Error Handling:**
   - Validates mandatory keys (`EmailTo`, etc.) and throws a `System.Exception` if a required value is missing.
   - Wrapped notification execution inside `Try Catch` with a `Finally` completion log.
3. **Secure Credential Retrieval:**
   - Uses `Get Secure Credentials` (`UiPath.Credentials.Activities`) to fetch credentials securely from Windows Credential Manager (`Module5_SMTP_Cred`).
4. **Email Notification Simulation:**
   - Replaces template placeholders (`{RUN_ID}`, `{TOTAL}`, `{SUCCESS}`, `{FAILED}`) dynamically in `strSubject` and `strBody`.
   - Uses a dummy email (`akansha.test@example.com`) and displays the formatted email using `Message Box` and `Log Message`.

## Configuration Structure (`Settings` Sheet)

| Name | Value |
| :--- | :--- |
| `RunId` | `RUN_2026_01` |
| `EmailTo` | `akansha.test@example.com` |
| `CredentialName` | `Module5_SMTP_Cred` |
| `EmailSubjectTemplate` | `RPA Run {RUN_ID} - Summary Report` |
| `EmailBodyTemplate` | `Run {RUN_ID} completed. Total: {TOTAL}, Success: {SUCCESS}, Failed: {FAILED}.` |

## Test Cases & Execution Evidence

### Case 1: Positive Test (Valid Config & Email Simulation)
- All mandatory config keys are present.
- `Config` validated successfully, placeholders replaced, and formatted email displayed via `Message Box`.

![Case 1 - Success Config & Email Simulation](Screenshot/case1_success_config.png.png)

### Case 2: Negative Test (Missing Mandatory Key)
- `EmailTo` value left blank in `Config.xlsx`.
- Workflow triggers `Throw` with `System.Exception`: `Mandatory config key missing: EmailTo`.

![Case 2 - Missing Mandatory Key Error](Screenshot/case2_missing_key.png.png)

## Author
**Akansha Pandey** ([@Aap2605](https://github.com/Aap2605))
