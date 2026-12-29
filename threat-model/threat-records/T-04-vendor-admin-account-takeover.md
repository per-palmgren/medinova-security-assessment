# Threat record T-04: Attacker takes over an IT vendor admin account

| Field | Record |
|---|---|
| **Threat ID** | T-04 |
| **Component or data flow** | Vendor administration: DF-15a IT vendor → admin sign-in (management network), followed by DF-15b–d admin access to the EHR system, the identity service and the patient portal. |
| **STRIDE category** | Elevation of Privilege |
| **Why this category** | The attacker goes from having no access to having administrator rights they were never given. The stolen sign-in itself is Spoofing, but we chose Elevation of Privilege because the admin rights are what make the damage so large. |
| **Threat scenario** | An attacker steals the credentials of one of the IT vendor's protected admin accounts, signs in to MediNova's management network and uses the account's administrator rights to reach the EHR system, the identity service and the patient portal. |
| **Attack path or prerequisite** | 1. The attacker gets the vendor account's credentials, for example by phishing a vendor employee or by breaching the vendor's own environment. 2. The attacker signs in remotely through the vendor's normal access route (DF-15a). 3. The account has admin rights in the management network and admin systems, so the attacker can reach the EHR system, the identity service and the patient portal (DF-15b–d), for example to read patient data, create new accounts or change permissions. **Prerequisites:** MediNova has one or two protected accounts for vendors in the management network and admin systems (E-027); the vendor can sign in at any time (A-004, low confidence); multi-factor authentication for vendor accounts is not confirmed (U-008, U-039). |
| **Potential consequence** | Confidentiality: patient data and health records can be read or copied in bulk. Integrity: accounts, permissions and records can be changed. Availability: systems can be shut down or encrypted with ransomware. Business: the activity uses a real admin account, so it may look like normal vendor work and go undetected. MediNova may have to report a personal data breach and could lose patient trust. |
| **Proposed control** | Require multi-factor authentication for every vendor and admin account, give each vendor employee a personal account instead of a shared one, and limit the account to the systems the vendor actually manages (least privilege). Open vendor access only when it is needed and approved (just-in-time access), and log and review all admin sign-ins. |
| **Assumptions and unknowns** | Assumption: the vendor can sign in at any time, but only to the services they deliver (A-004, low confidence). Unknown: which services the vendor manages and what access they have (U-006); whether MFA is required for admin and vendor accounts (U-008); where the vendor accounts live (management network, AD or Entra ID) and whether several people share them (U-039); whether admin sign-ins are logged and reviewed (U-014); what the recent security review found (U-040). |

## PASTA: from this threat to risk R-04

STRIDE tells us what kind of threat this is (Elevation of Privilege). The seven PASTA stages show why it deserves priority.

| Stage | T-04 at MediNova |
|---|---|
| 1. Business objectives | The IT vendor must be able to manage MediNova's systems without anyone else being able to use that access. Care depends on patient records, sign-in and the patient portal being correct, private and available. |
| 2. Technical scope | Management network and admin sign-in, EHR system, identity service and patient portal. Users: the IT vendor's staff. Which services the vendor manages is only partly known (U-006). |
| 3. Decomposition | DF-15a to DF-15d. The vendor signs in from outside MediNova and crosses into the management network (DF-15a). From there, admin access to the EHR system, the identity service and the patient portal is an assumption (DF-15b–d, U-006). |
| 4. Threat analysis | The attacker is most likely an external criminal who wants to steal patient data or demand a ransom. The vendor is an attractive way in because one account may open several systems. |
| 5. Weakness analysis | MFA for vendor accounts is not confirmed (U-008, U-039), the accounts may be shared (U-039), and the vendor can probably sign in at any time (A-004, low confidence). The accounts are described as specially protected (E-027), but not how. |
| 6. Attack modelling | Phish a vendor employee or breach the vendor, sign in as the vendor (DF-15a), use the admin rights to reach the central systems (DF-15b–d), then copy data, change accounts or shut systems down. That a password alone is enough is not confirmed. |
| 7. Risk and impact | Likelihood 3, impact 5, score 15, High (proposed, [R-04](../../risk/risk-register-v1.md)). Treatment: MFA, personal accounts, least privilege, access only when needed, and logging. The likelihood should go down if MFA and personal accounts are confirmed, and up if they are shown to be missing. |
