# Migraine App

A patient-facing SMART on FHIR app that lets patients track fictional migraines and save them to a synthetic sandbox patient. Patients sign in to the SMART Health IT R4 sandbox to see a synthetic patient's identity, create migraine Observations with date and time, length, intensity, medication, and additional notes, and review episode counts in a monthly calendar. The sandbox uses synthetic patients. The migraine diary is a demo and is not a secure medical record.

The opening sign-in and patient views use the **Migraine App** brand logo. The opening page contains a colorful patient sign-in card and waits for the user to choose **Sign in as a patient** before starting SMART authorization. The signed-in view does not repeat the former “Patient record” page heading.

- **App:** https://stephanieamack.github.io/Migraine-App/launch.html
- **Repository:** https://github.com/StephanieAmack/Migraine-App

## Launch instructions

| Item | Value |
| --- | --- |
| First URL to open | `https://stephanieamack.github.io/Migraine-App/launch.html` |
| Sandbox | SMART Health IT R4 sandbox (`launch.smarthealthit.org`), using synthetic patient records |
| Launch mode | Patient standalone launch (sandbox launch type `3`) |
| Settings to enter | None. `launch.html` contains the sandbox and SMART launch configuration. |

The repository root and `index.html` are not standalone landing pages. They redirect to `launch.html` unless the browser is completing an OAuth authorization callback.

Steps:

1. Open the first URL above. The branded patient sign-in page remains open until you choose **Sign in as a patient**.
2. The page redirects to the SMART sandbox. Sign in as a sandbox test patient and select **Approve** on the authorization screen.
3. The sandbox returns to `index.html`. **Success:** the page shows the signed-in patient's identity and migraine diary.
4. Use the diary form to enter a fictional migraine date/time, intensity, duration, medication, and notes. Select **Save demo entry**.
5. Review the entry in **Saved demo entries** and the monthly calendar. Use the month buttons to look at other months; select **Remove entry** to delete a demo Observation from the sandbox patient.

If sign-in fails, open the launch URL again and check the authorization error.

## Requirement 1: Working app and clear purpose

**Who it is for:** students learning patient-facing SMART on FHIR and basic health-app interface patterns.
**Purpose:** practice showing a sandbox patient's record and logging migraine episodes in a simple diary UI.
**What the user can do:**

- Sign in as a patient in the SMART sandbox and see the Patient's name, gender, date of birth, and age.
- Add a fictional migraine entry with date/time, intensity from 1 to 10, duration, medication, and notes/comments.
- See saved demo entries and a monthly calendar showing the total number of logged episodes and per-day counts.
- Remove demo entries saved to the signed-in synthetic patient.

Each migraine diary entry is stored as a FHIR R4 `Observation` in the signed-in synthetic sandbox patient record. The app creates, searches, and deletes its migraine Observations through SMART authorization.

## Requirement 2: FHIR data retrieval and use

**Sandbox:** `https://launch.smarthealthit.org/v/r4/sim/…/fhir` (FHIR R4, synthetic patient data).

| Resource | Requests | Used for |
| --- | --- | --- |
| Patient | `client.patient.read()` for the authorized patient | Patient name, gender, birth date, and calculated age |
| Observation | `POST Observation`, `GET Observation?patient={id}&code=http://snomed.info/sct|37796009`, and `DELETE Observation/{id}` | Create, read, and remove migraine diary episodes |

Each migraine episode is an R4 `Observation` with status `final`, code `http://snomed.info/sct|37796009` ("Migraine"), the signed-in Patient in `subject`, `effectiveDateTime` for the episode, and components for intensity, duration in minutes, medication, and notes. The app searches and refreshes the diary after create and delete operations.

## Requirement 3: SMART workflow and settings

Library: [`fhirclient.js` 3.0.1](https://docs.smarthealthit.org/client-js/), loaded from jsDelivr.

| Component | In this app |
| --- | --- |
| Launch type | Standalone patient launch, started by opening `launch.html`. The SMART Health IT sandbox launch options select patient standalone mode (type `3`) and ask the sandbox to select the patient during sign-in. |
| FHIR server base URL (`iss`) | `sandboxIss`, built by `launch.html` as `https://launch.smarthealthit.org/v/r4/sim/{encoded launch options}/fhir`. A SMART `iss` query parameter can override the default sandbox URL. |
| Client ID | `my_web_app`, the public client ID used by this sandbox example. There is no client secret in the static app. |
| Requested scopes | `launch/patient openid fhirUser patient/Patient.read patient/Observation.read patient/Observation.write`. These scopes cover signed-in Patient identity and reading, creating, and deleting migraine Observation resources. |
| Redirect URI | `index.html`, resolved relative to the hosted launch page (for this repository: `https://stephanieamack.github.io/Migraine-App/index.html`). Open the hosted HTTPS launch page rather than a local `file://` copy so the browser can return to the app after authorization. |
| Starting authorization | `launch.html` calls `FHIR.oauth2.authorize({ clientId, scope, redirectUri, iss })`, which redirects the browser to the sandbox authorization flow. |
| Completing authorization | `index.html` calls `FHIR.oauth2.ready()` to complete sign-in and obtain the authorized client. `client.patient.read()` reads identity, and `client.request()` searches, creates, and deletes migraine Observations. |

Flow: `launch.html` → sandbox patient sign-in and approval → redirect to `index.html` → authorized Patient read and migraine Observation search/create/delete → browser displays identity, diary, and calendar.

```mermaid
sequenceDiagram
  autonumber
  actor U as Patient/student
  participant L as launch.html (GitHub Pages)
  participant A as SMART sandbox authorization
  participant I as index.html (GitHub Pages)
  participant F as SMART Health IT R4 FHIR

  U->>L: Open launch.html
  L->>A: Start patient standalone authorization
  A-->>U: Select sandbox patient and approve
  A->>I: Redirect to index.html with authorization response
  I->>A: Complete SMART authorization
  I->>F: Read authorized Patient
  F-->>I: Patient identity
  I->>F: Search migraine Observation resources
  F-->>I: Saved migraine Observations
  I->>I: Show identity, diary and calendar
  U->>I: Save fictional migraine entry
  I->>F: POST Observation with Patient subject
  F-->>I: Created Observation
  I->>F: Refresh migraine search
```

## Requirement 4: Accurate and understandable information

- Patient identity fields are labeled **Name**, **Gender**, **Date of birth**, and **Age**. Missing identity fields show **Not recorded**.
- The diary labels episode date/time, intensity, duration, medication, and notes. Intensity must be a whole number from 1 to 10; duration must be at least one minute. Medication and notes may be left blank.
- The monthly calendar provides previous/next navigation, a monthly episode total, and visible text counts for days with entries. Counts represent diary entries (episodes), not unique dates; a day with multiple entries shows that number.
- Diary status, empty, and validation messages are text. User-entered medication and notes are displayed as text rather than interpreted as HTML.

## Requirement 5: Responsible development and limitations

- **Synthetic data only:** this project is a class/demo app for the SMART Health IT sandbox. Do not connect it to a real patient's account or enter real health information.
- **Synthetic server writes:** migraine entries are written to the authorized SMART sandbox patient as synthetic FHIR Observations. This demonstrates create/read/delete behavior, not storage of real patient health information.
- **FHIR write limitations:** sandbox support and permission rules determine whether create/delete requests succeed. The app shows a plain-language error and does not claim success until the sandbox responds.
- **Public static site:** GitHub Pages hosts the app files; it is not a backend and does not provide secure patient-data storage.
- **Learning prototype:** this demo is not intended for clinical decisions or real patient care. A production patient app would need an appropriate secure data service, privacy/security controls, consent and access design, and review against applicable regulations and interoperability requirements.
## Files

| File | Purpose |
| --- | --- |
| `launch.html` | Starts patient standalone SMART sign-in with `FHIR.oauth2.authorize()`. |
| `index.html` | OAuth redirect target; patient identity, local migraine diary, and monthly calendar. |
| `.nojekyll` | Serves files as-is on GitHub Pages. |
| `README.md` | Project description, launch instructions, behavior, and limitations. |

## Publishing your own copy

1. Fork this repository, keeping `.nojekyll`.
2. In **Settings → Pages**, choose **Deploy from a branch**, **main**, and **/(root)**, then save.
3. Open `https://<owner>.github.io/<repo>/launch.html` over HTTPS and sign in to the SMART sandbox.

References: [SMART App Launch](https://hl7.org/fhir/smart-app-launch/) · [FHIR R4](https://hl7.org/fhir/R4/) · [fhirclient.js](https://docs.smarthealthit.org/client-js/) · [LOINC](https://loinc.org/)
