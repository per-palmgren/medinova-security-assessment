# Threat record T-02: Patient views another patient's lab results


| Field | Record |
|---|---|
| **Threat ID** | T-02 |
| **Component or data flow** | Viewing lab results: DF-04 Patient → patient portal (DMZ) → DF-05 EHR system → DF-06 medical record database → DF-07 results displayed to the patient. |
| **STRIDE category** | Information Disclosure |
| **Threat scenario** | A patient who is logged in with their own account changes the patient ID in a request for lab results. If the system does not check that the results belong to that patient, it returns another patient's lab results. |
| **Attack path or prerequisite** | 1. The attacker logs in to the portal as themselves. 2. They request their own lab results and notice an ID in the request. 3. They change it to another patient's ID and send the request again. 4. The EHR system fetches the results without checking who owns them, and the portal displays them. **Prerequisites:** the portal is reachable from the internet (E-021); the request contains an ID that the patient can change (not confirmed); the check of who owns the results is missing or flawed (not confirmed, U-035). |
| **Potential consequence** | Confidentiality: health data and lab results are disclosed to an unauthorised person. If the attack can be repeated with many IDs, many patients could be affected. Patients: distress or harm from having sensitive health information exposed. Business: MediNova may have to report a personal data breach and could lose patient trust. |
| **Proposed control** | Check on the server side, for every request, that the requested lab results belong to the logged-in patient, using the identity from the authenticated session and never an ID sent by the user. Deny by default, and log and alert on denied attempts. |
| **Assumptions and unknowns** | Assumption: the EHR system matches results to the correct identity (A-012, low confidence, the firewall administrator said he thinks so). Unknown: where the ownership check is done (U-035); how the EHR system knows which patient is logged in when the identity comes from Entra ID (U-041); who manages the EHR system (U-037); whether access to patient data is logged (U-014). |
