# Threat record T-02: Patient views another patient's lab results


| Field | Record |
|---|---|
| **Threat ID** | T-02 |
| **Component or data flow** | Viewing lab results: DF-04 Patient → WAF → patient portal (DMZ) → DF-05 EHR system → DF-06 medical record database → DF-07 results displayed to the patient. |
| **STRIDE category** | Information Disclosure |
| **Why this category** | A patient's lab results are disclosed to a person who is not authorised to see them. |
| **Threat scenario** | A patient who is logged in with their own account changes the patient ID in a request for lab results. If the system does not check that the results belong to that patient, it returns another patient's lab results. |
| **Attack path or prerequisite** | 1. The attacker logs in to the portal as themselves. 2. They request their own lab results and notice an ID in the request. 3. They change it to another patient's ID and send the request again. 4. The EHR system fetches the results without checking who owns them, and the portal displays them. **Prerequisites:** the portal is reachable from the internet (E-021); the request contains an ID that the patient can change (not confirmed); the check of who owns the results is missing or flawed (not confirmed, U-035). |
| **Potential consequence** | Confidentiality: health data and lab results are disclosed to an unauthorised person. If the attack can be repeated with many IDs, many patients could be affected. Patients: distress or harm from having sensitive health information exposed. Business: MediNova may have to report a personal data breach and could lose patient trust. |
| **Proposed control** | Check on the server side, for every request, that the requested lab results belong to the logged-in patient, using the identity from the authenticated session and never an ID sent by the user. Deny by default, and log and alert on denied attempts. |
| **Assumptions and unknowns** | Assumption: the EHR system matches results to the correct identity (A-012, low confidence, the firewall administrator said he thinks so). Unknown: where the ownership check is done (U-035); how the EHR system knows which patient is logged in when the identity comes from Entra ID (U-041); who manages the EHR system (U-037); whether the web application firewall (WAF) detects or blocks a changed ID (U-043); whether access to patient data is logged (U-014). |

## PASTA: from this threat to risk R-02

STRIDE tells us what kind of threat this is (Information Disclosure). The seven PASTA stages show why it deserves priority.

| Stage | T-02 at MediNova |
|---|---|
| 1. Business objectives | Patients must be able to see their own lab results, and nobody else's. A leak of health data harms patients and their trust in MediNova. |
| 2. Technical scope | Patient portal (DMZ), Entra ID, EHR system and medical record database. Users: patients. Who manages the EHR system is unknown (U-037). |
| 3. Decomposition | DF-04 to DF-07. The request crosses from the internet into the portal and on to the EHR system and database. Identity comes from Entra ID, and how the EHR system learns which patient is logged in is unknown (U-041). |
| 4. Threat analysis | The attacker can be any person with their own patient account, motivated by curiosity about someone or by getting hold of health data. No admin rights are needed. |
| 5. Weakness analysis | A missing or flawed check that the results belong to the logged-in patient. Not confirmed (U-035, A-012 with low confidence). |
| 6. Attack modelling | Log in as themselves, request own results, find an ID in the request, change it, send it again. That the request contains a changeable ID is not confirmed. |
| 7. Risk and impact | Likelihood 3, impact 5, score 15, High ([R-02](../../risk/risk-register-v1.md)). Treatment: server-side ownership check on every request. The likelihood should go down if a test shows the check works, and up if a test shows it is missing. |
