# Migraine App

A patient-facing SMART on FHIR app that lets patients track their migraines. Patients can record migraines in a diary whhere the patient can add time and date of migraine, length, intensity, what medications were taken (if any), and any additional notes. The patient signs in against the SMART Health IT R4 sandbox and sees their identity and medications. Diary entries are stored only in the current browser and device; they are not sent to FHIR or to a server. Do not enter real health information.


## Files

| File | Purpose |
| --- | --- |
| `index.html` | App home and OAuth redirect target. Shows patient identity and recent requested observations. |
| `launch.html` | Patient standalone launch. Calls `FHIR.oauth2.authorize()`. |
| `health.html` | Static hosting smoke check. |
| `.nojekyll` | Serves the files as-is on GitHub Pages. |
| `README.md` | Publishing instructions and how to sign in. |

## Publish and verify

1. Put these files, including `.nojekyll`, at the root of a GitHub project repository and push them to `main`.
2. In **Settings → Pages → Build and deployment**, select **Deploy from a branch**, then **main** and **/(root)**. Save.
3. After deployment, open `launch.html` and sign in as a patient. The app opens `index.html` and shows the patient's identity and recent results.

| Page | Default GitHub Pages URL |
| --- | --- |
| App, after sign-in | `https://<owner>.github.io/<repo>/` |
| Health check | `https://<owner>.github.io/<repo>/health.html` |
| Patient sign-in | `https://<owner>.github.io/<repo>/launch.html` |

These URLs assume a project site with the default domain. A repository named `<owner>.github.io` publishes at `https://<owner>.github.io/`, with the file paths directly under that root. [GitHub Pages setup](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)

## Patient sign-in

`launch.html` starts a standalone launch at the [SMART Health IT R4 sandbox](https://launch.smarthealthit.org/). After authorization, `index.html` reads the signed-in Patient and searches that patient's Observations for height, blood pressure, HDL, and LDL. It does not read other resource types. [HL7 SMART App Launch](https://hl7.org/fhir/smart-app-launch/app-launch.html)

## Migraine diary demo

The diary lets a sandbox patient add fictional migraine episodes with a date and time, intensity from 1 to 10, duration, medication, and notes/comments. A monthly calendar summarizes episode counts by day. Entries are stored in that browser's local storage under the sandbox patient ID; they are not saved to the FHIR server, shared, or synced across devices. Clearing browser storage removes them. This is a learning demo, not secure storage for actual patient information.
