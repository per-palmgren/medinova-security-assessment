# Threat record T-01: Patient account takeover with stolen credentials


| Field | Record |
|---|---|
| **Threat ID** | T-01 |
| **Component or data flow** | Patient login: DF-01 Patient → WAF → patient portal (DMZ) → DF-02 Entra ID (cloud) → DF-03 patient account. Followed by DF-04–DF-07 (viewing lab results). |
| **STRIDE category** | Spoofing |
| **Threat scenario** | An attacker logs in to the patient portal as a real patient with that patient's stolen username and password, receives a valid session from Entra ID and views the patient's lab results. |
| **Attack path or prerequisite** | 1. The attacker gets the patient's password, for example through phishing or a password reused from another breach. 2. The attacker logs in over the public internet. The WAF lets the request through because it looks like a normal login. 3. Entra ID accepts the password and issues a token, and the portal fetches the results (DF-05). **Prerequisites:** the portal is reachable from the internet (E-021); patients authenticate only against Entra ID (E-022, E-023); a password alone is enough to log in (not confirmed, U-009). |
| **Potential consequence** | Confidentiality: the patient's health data and lab results are disclosed to an unauthorised person. Patients: possible harm or distress, and the attacker could book or cancel appointments in the patient's name. Business: the login looks legitimate, so it may go undetected. MediNova may have to report a personal data breach and could lose patient trust. |
| **Proposed control** | Require multi-factor authentication for patient sign-in in Entra ID, so that a stolen password alone is not enough to log in. |
| **Assumptions and unknowns** | Unknown: whether patient sign-in requires more than a password (U-009); whether the WAF or Entra ID limits repeated failed logins (U-014); whether access to patient data is logged (U-014). Assumption: patients log in with username and password, based on the course material, not confirmed for MediNova. |
