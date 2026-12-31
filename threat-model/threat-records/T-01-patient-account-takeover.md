# Threat record T-01: Patient account takeover with stolen credentials


| Field | Record |
|---|---|
| **Threat ID** | T-01 |
| **Component or data flow** | Patient login: DF-01 Patient → WAF → patient portal (DMZ) → DF-02 Entra ID (cloud) → DF-03 patient account. Followed by DF-04–DF-07 (viewing lab results). |
| **STRIDE category** | Spoofing |
| **Why this category** | The attacker pretends to be the patient and the system accepts the false identity, so the sign-in is what fails and the disclosed lab results are the consequence. |
| **Threat scenario** | An attacker logs in to the patient portal as a real patient with that patient's stolen username and password, receives a valid session from Entra ID and views the patient's lab results. |
| **Attack path or prerequisite** | 1. The attacker gets the patient's password, for example through phishing or a password reused from another breach. 2. The attacker logs in over the public internet. The WAF lets the request through because it looks like a normal login. 3. Entra ID accepts the password and issues a token, and the portal fetches the results (DF-05). **Prerequisites:** the portal is reachable from the internet (E-021); patients authenticate only against Entra ID (E-022, E-023); a password alone is enough to log in (not confirmed, U-009). |
| **Potential consequence** | Confidentiality: the patient's health data and lab results are disclosed to an unauthorised person. Patients: possible harm or distress, and the attacker could book or cancel appointments in the patient's name. Business: the login looks legitimate, so it may go undetected. MediNova may have to report a personal data breach and could lose patient trust. |
| **Proposed control** | Require multi-factor authentication for patient sign-in in Entra ID, so that a stolen password alone is not enough to log in. |
| **Assumptions and unknowns** | Unknown: whether patient sign-in requires more than a password (U-009); whether the WAF or Entra ID limits repeated failed logins (U-042); whether access to patient data is logged (U-014). Assumption: patients log in with username and password, based on the course material, not confirmed for MediNova. |

## PASTA: from this threat to risk R-01

STRIDE tells us what kind of threat this is (Spoofing). The seven PASTA stages show why it deserves priority.

| Stage | T-01 at MediNova |
|---|---|
| 1. Business objectives | Patients must be able to use the portal safely, and nobody else should be able to act in their name. A stolen account harms the patient and their trust in MediNova. |
| 2. Technical scope | WAF, patient portal (DMZ), Entra ID and the patient account, and the lab results that the account gives access to. Users: patients. |
| 3. Decomposition | DF-01 to DF-03 for sign-in, then DF-04 to DF-07 for lab results. The request crosses from the internet through the WAF into the portal (E-021, E-022). Patients are authenticated only by Entra ID (E-023), so the rest of the flow relies on that sign-in being correct. |
| 4. Threat analysis | The attacker is most likely an external criminal using phishing or passwords leaked from other services, or someone who knows the patient and wants to see their health data. No admin rights are needed. |
| 5. Weakness analysis | A password alone may be enough to sign in. Not confirmed (U-009, A-013 with low confidence). Whether repeated failed sign-ins are limited is also unknown (U-042). |
| 6. Attack modelling | Steal the password, sign in over the internet as the patient, receive a valid session from Entra ID, view the lab results. MFA would break the chain at the sign-in step. |
| 7. Risk and impact | Likelihood 4, impact 4, score 16, High ([R-01](../../risk/risk-register-v1.md)). Treatment: MFA for patients, and lockout or delay after repeated failed sign-ins. The likelihood should go down if MFA is confirmed, and up if logs show that patient accounts have been taken over. |
