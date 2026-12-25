# STI Case History

A SMART on FHIR app for public health disease investigators. It shows a patient's past STI test results, diagnoses, prescriptions, and allergies from the provider's EHR in one timeline, so an investigator can tell a new infection from a past one without calling or visiting the provider.

- **App:** https://chanheek.github.io/sti-case-history/
- **Repository:** https://github.com/chanheeK/sti-case-history
- **Built for:** HL7 Break the Code, Fall 2026 credential
- All data used by this app is synthetic.

## Launch instructions

The app uses the SMART Health IT R4 sandbox, which resets every night. Load the demo case first.

1. Open https://chanheek.github.io/sti-case-history/load-demo.html and click **Load demo case**. Wait for "Loaded."
2. Open https://chanheek.github.io/sti-case-history/
3. Under **My assigned cases**, click **Review history** for case DEMO-STI-0001 (Riley Testcase).
4. On the sandbox screens, sign in if asked, then click **Approve** to grant read-only access.
5. You should see "Riley Testcase · male · 1994-06-02", record counts for lab results, diagnoses, prescriptions, and allergies, and a history timeline starting with **2026-11-30, RPR titer 1:32**.
6. Check **Show STI-related records only**. The general records (blood counts, cholesterol, bronchitis) disappear and only the STI history remains.

To try any other sandbox patient, click **Sign in and choose a patient** on the first page, pick any clinician, then pick a patient.

No settings need to be entered. The launch mode is provider standalone and the client ID is public (see Requirement 3).

## Requirement 1: Working app and clear purpose

**User:** Public health disease investigators (Disease Intervention Specialists) reviewing reported STI cases.

**Problem:** An electronic case report (eCR) usually covers only the current visit. Surveillance systems hold reported positive results, but not the clinical detail investigators need to judge a case: negative tests, treatment history, and allergies. Investigators get this by phone or fax from the provider, or by signing in to each hospital's portal separately.

**What the user can do:** Open an assigned case, sign in to the provider's EHR with SMART, and see the patient's past tests, diagnoses, prescriptions, and allergies in one timeline. In the demo case, syphilis was treated with penicillin in 2023 and the RPR titer fell from 1:64 to 1:2, then rose to 1:32 in 2026 with no treatment recorded yet. That points to reinfection and a need for treatment follow-up.

**Changes from the starter app:**

1. Case list screen. Opening a case starts SMART sign-in for that case's patient.
2. Provider standalone launch instead of patient standalone. The signed-in user (investigator) and the patient are different people.
3. Scopes reduced to the five read-only resource types the app needs. Immunizations are no longer requested.
4. All pages of search results are retrieved. The starter app stopped at 20 records, which cut off older history.
5. Tests, diagnoses, prescriptions, and allergies in one timeline sorted by date, with type labels.
6. STI filter using CSTE Reportable Condition Trigger Codes (RCTC), with a keyword fallback for records without codes.
7. Record counts per resource type that separate "found", "no records in this EHR", and "could not load".
8. A notice explaining what the view does not show.
9. The starter's patient summary QR feature was replaced with a case transfer link for investigators (see Requirement 6).

## Requirement 2: FHIR data retrieval and use

**Sandbox:** SMART Health IT R4 sandbox (https://launch.smarthealthit.org). Demo data is stored on its FHIR server, https://r4.smarthealthit.org.

| Resource | Request | How the app uses it |
|---|---|---|
| Patient | `client.patient.read()` (GET `Patient/{id}`) | Name, sex, and birth date at the top of the page |
| Observation | GET `Observation?category=laboratory&patient={id}&_count=100` | Test rows: test name, result or titer, date |
| Condition | GET `Condition?patient={id}&_count=100` | Diagnosis rows: diagnosis, clinical status (active, resolved), onset date |
| MedicationRequest | GET `MedicationRequest?patient={id}&_count=100` | Treatment rows: medication, status, dosage text, date ordered |
| AllergyIntolerance | GET `AllergyIntolerance?patient={id}&_count=100` | Allergy rows: substance, status, criticality |

**How the resources relate:** every Observation, Condition, MedicationRequest, and AllergyIntolerance points to the patient through `subject.reference` (or `patient.reference`). The app searches each type with `patient={id}`, where `{id}` is the patient in the SMART launch context (`client.patient.id`).

**Paging:** requests use `pageLimit: 0` in fhirclient, which follows every `next` link in the search Bundle, so older records are not cut off.

The code is in `index.html`: the `SOURCES` list defines the requests, `load()` sends them, and `observationRow`, `conditionRow`, `medicationRow`, and `allergyRow` turn each resource into a timeline row.

## Requirement 3: SMART workflow and settings

**Library:** fhirclient.js 3.0.1 (`FHIR.oauth2.authorize()` and `FHIR.oauth2.ready()`).

| Setting | Value and explanation |
|---|---|
| Launch type | **Provider standalone.** The app starts outside the EHR. In `launch.html`, the first value of `launchOptions` is `2`, which tells the sandbox to show a clinician login. The sandbox has no public health user type, so a clinician account stands in for the investigator. When a case is opened, its patient ID is passed in the URL (`launch.html?patient=...`) and given to the sandbox as the patient context. Without it, the sandbox shows its own patient picker. |
| FHIR server (iss) | `sandboxIss` in `launch.html`, a SMART Health IT R4 sandbox URL built from `launchOptions`. fhirclient appends `/.well-known/smart-configuration` to this URL to discover the authorization and token endpoints. |
| Client ID | `my_web_app`. It identifies the app to the authorization server and is public. This is a browser app (a public client), which cannot keep a secret, so it has **no client secret**. An access token is different again: it is issued after authorization, is short-lived, and is never stored in the code. |
| Scopes | `launch/patient` (patient context), `openid fhirUser` (who is signed in), and read-only `patient/Patient.read`, `patient/Observation.read`, `patient/Condition.read`, `patient/MedicationRequest.read`, `patient/AllergyIntolerance.read`. Allergies are included because a penicillin allergy changes syphilis treatment. Immunizations are not requested, because syphilis, chlamydia, and gonorrhea have no vaccine. The server may grant fewer scopes than requested; granted scopes come back in the token response. |
| Redirect URI | `index.html`, which fhirclient turns into the full GitHub Pages URL. The browser returns here with the authorization code. It must match the registered redirect URI so the code cannot be delivered to another site. |

**Flow:**

1. `launch.html` calls `FHIR.oauth2.authorize()` with the settings above. fhirclient retrieves the SMART configuration, creates a PKCE code challenge and a `state` value, and sends the browser to the sandbox's authorization endpoint.
2. The investigator signs in and approves the requested scopes.
3. The sandbox redirects to `index.html` with an authorization code.
4. `index.html` calls `FHIR.oauth2.ready()`. fhirclient checks `state`, sends the code and the PKCE code verifier to the token endpoint, and receives an access token with the granted scopes and the patient ID.
5. `ready()` returns a client. `client.getFhirUser()` is the signed-in user and `client.patient.id` is the patient. Every `client.request()` sends the access token as `Authorization: Bearer ...`.

```mermaid
sequenceDiagram
    autonumber
    actor I as Disease investigator
    participant L as launch.html (GitHub Pages)
    participant S as SMART sandbox (auth)
    participant X as index.html (GitHub Pages)
    participant F as SMART Health IT R4 FHIR
    participant J as jose (CDN)
    participant V as api.vaxx.link

    Note over I,F: Sign-in
    I->>X: Review history on assigned case
    X->>L: Open launch.html?patient=...&practitioner=...
    L->>S: authorize(), launch type 2, patient/*.read scopes, PKCE, state
    S-->>I: Investigator login + approve scopes
    S->>X: Redirect to index.html with ?code
    X->>S: ready(): exchange code + PKCE verifier
    S-->>X: access_token + patient ID in context

    Note over I,F: Case history
    X->>F: Patient/{id}
    X->>F: Observation?category=laboratory, Condition, MedicationRequest, AllergyIntolerance ?patient={id} (all pages)
    F-->>X: Resources
    X->>X: Count per type, sort by date, build timeline
    X-->>I: Record counts + history timeline

    Note over I,F: STI filter
    I->>X: Show STI-related records only
    X->>X: Match RCTC codes (rctc-sti-codes.json), keyword fallback
    X-->>I: STI rows with match type

    Note over I,V: Case transfer link
    I->>X: Create transfer link
    X->>X: STI rows to FHIR document Bundle (Composition)
    X->>J: CompactEncrypt(Bundle), alg=dir, enc=A256GCM
    J-->>X: JWE + random key
    X->>V: POST /api/shl {passcode, exp}
    V-->>X: {id, managementToken}
    X->>V: POST /api/shl/{id}/file, body: JWE
    V-->>X: 200 OK
    X->>X: Build SHL payload {url, key, exp, flag P, label}
    X-->>I: Viewer link + QR code + 6-digit passcode
```

## Requirement 4: Accurate and understandable information

- **Record counts:** each resource type shows the number found, "no records in this EHR", or "could not load". A failed request is never shown as an empty list.
- **Missing values:** a record with no date shows "date not recorded", no result shows "result not recorded", no status shows "status not recorded".
- **No records is not "none":** "no records in this EHR" means this EHR returned nothing. It does not mean the patient had no infection, treatment, or allergy. For example, zero allergy records does not mean no known allergies; that would be a separate recorded entry.
- **Notice on every case:** the view shows one EHR only, records from other facilities do not appear, and medication entries are prescriptions, not confirmed administration.
- **STI filter:** each matched record shows whether it matched by RCTC code or by keyword, so the user can see how it was selected.

## Requirement 5: Responsible development

- **Synthetic data:** the sandbox patients are synthetic. The demo case (investigator Jordan Rivera, patient Riley Testcase) is invented and loaded from `sti-demo-bundle.json` by `load-demo.html`.
- **Read-only access:** all requested scopes are `.read`. The app cannot create, change, or delete records.
- **Secrets:** the app has no client secret and no passwords. The access token is kept by fhirclient in the browser's `sessionStorage` for the current tab only. It is not written to the repository, the page, or any file. "Back to case list" clears it. The demo video does not show token values.
- **Limitations:**
  - Shows records from one EHR only.
  - Prescriptions are shown, not confirmed administration.
  - The case list is built into the app. In practice it would come from the surveillance system (for example, MEDSS), and the app would open from the case view.
  - The demo passes the patient ID directly. In practice the app would find the patient in the EHR using the MRN or order ID that comes with the eCR and ELR.
  - Investigators do not have SMART access to provider EHRs today. This is a prototype that assumes that access exists.
  - The STI code list is a fixed extract from RCTC release 2026-06-26 (`rctc-sti-codes.json`). A production version would load the current value sets from eRSD. RCTC is built to catch possible cases, so the filter may include some records that are not STI-related.
  - The case transfer link uses a public SMART Health Link demo server. A real deployment would host its own and follow the ICCR process (see Requirement 6).

## Requirement 6: Kill the Clipboard

This app is for investigators, not patients, so it may not meet the patient-facing condition. It does include a sharing component for a gap investigators face.

**Use case:** when a patient with an STI moves to another state, the case is transferred to that state's STI program. STI programs share case information across states through ICCR (Interstate Communication Control Record) contacts, now listed on CSTE's HIV-STI out-of-jurisdiction contact board. The initiating investigator gathers locating, medical, and risk information for their own ICCR contact, who sends it to the receiving jurisdiction by a method that jurisdiction accepts.

**What it shares:** the medical part only: STI-related tests, diagnoses, prescriptions, and allergies, as a FHIR document Bundle. General records (for example, cholesterol or bronchitis) are left out.

**How it works:** clicking **Create transfer link** encrypts the Bundle with a new random key, uploads only the encrypted file, and shows a SMART Health Link, a QR code, and a 6-digit passcode. The key is inside the link and never sent to the server. The link expires in 24 hours. The passcode is given separately; a wrong passcode is rejected and attempts are limited. The link label contains no patient name.

**What the recipient sees:** the SMART Health Link viewer asks for the passcode, then shows "STI case transfer" with the patient, diagnoses, medications, and lab results.

**What it reduces:** faxing records or reading them over the phone, and retyping them in the receiving state's system.

**Limits and next steps:** this is a prototype of the clinical part of a transfer. Locating and risk information, the referral itself, and case status still go through ICCR contacts. A real implementation would follow the ICCR process, the CDC Data Security and Confidentiality Guidelines, and each state's data sharing agreement, including who receives the link and how the passcode is delivered. SMART Health Links do not verify the recipient's identity, and whether a receiving state accepts this method depends on its sharing protocol.

## Files

| File | Purpose |
|---|---|
| `index.html` | Case list, SMART `ready()`, FHIR requests, timeline, filter, transfer link |
| `launch.html` | SMART `authorize()` with launch settings and scopes |
| `load-demo.html` | Loads the demo case into the sandbox |
| `sti-demo-bundle.json` | Synthetic demo case (transaction Bundle) |
| `rctc-sti-codes.json` | STI trigger codes extracted from RCTC release 2026-06-26 |

Based on the Break the Code starter app (forked from samoanGuy7/Smart-App).
