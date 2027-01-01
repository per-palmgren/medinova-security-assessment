# Threat record T-03: Patient record access cannot be reliably traced

| Field | Record |
|---|---|
| **Threat ID** | T-03 |
| **Component or data flow** | Patient results viewing and staff journal access: DF-04–DF-07 and DF-11, involving the patient portal, EHR system and medical record database. |
| **STRIDE category** | Repudiation |
| **Why this STRIDE category?** | This threat is classified as Repudiation because a user may deny accessing a patient record. If audit logs are missing or incomplete, MediNova may be unable to verify who accessed the record, when it happened or what action was performed. |
| **Threat scenario** | A patient or employee accesses patient information and later denies having accessed it. If access logs are missing or incomplete, MediNova may be unable to establish who accessed which patient record, when the access occurred or what action was performed. |
| **Attack path or prerequisite** | 1. A patient accesses results through the patient portal (DF-04–DF-07), or an employee accesses a patient journal through the staff access flow (DF-11). 2. The system fails to record sufficient information about the access, such as the authenticated user identity, patient record and timestamp. 3. The user denies having accessed the record, and MediNova cannot reliably verify the activity. **Prerequisites:** Access logging may be missing or incomplete (not confirmed, U-014). Log retention (U-044), responsibility for managing and protecting logs (U-045), log review (U-046) and log integrity (U-047) are unknown. |
| **Potential consequence** | MediNova may be unable to investigate unauthorised access or establish who viewed a patient's information. This can delay incident investigations, make accountability difficult and reduce trust in the organisation's ability to protect patient data. |
| **Proposed control** | Record every patient record access with the authenticated user identity, patient record identifier, timestamp and action. Protect logs against unauthorised modification or deletion, restrict access to them and review suspicious activity regularly. |
| **Assumptions and unknowns** | Unknown: whether every patient record view is logged (U-014); how long logs are retained (U-044); who is responsible for managing and protecting logs (U-045); who reviews logs and how often (U-046); and whether logs can be modified or deleted without detection (U-047). These conditions have not been confirmed. |

## PASTA reasoning

**1. Business objectives:** MediNova needs to protect patient information and maintain accountability for access to medical records. It must also be able to investigate and verify access when questions or incidents arise.

**2. Technical scope:** The analysis concerns the patient portal, EHR system, medical record database and the access-log mechanisms associated with patient record viewing.

**3. Decomposition:** Patient results are requested through the patient portal and retrieved through the EHR system (DF-04–DF-07). The relevant question is whether access events are recorded and can be linked to the authenticated user, patient record, timestamp and action.

**4. Threat analysis:** A user who has accessed a patient record may later deny having done so. This is a Repudiation threat if MediNova cannot produce reliable evidence of the access.

**5. Weakness analysis:** The completeness, retention, ownership, review and integrity of patient record access logs have not been fully established (U-014, U-044–U-047).

**6. Attack modelling:** A user accesses patient results through the portal and EHR. If the access is not adequately recorded, or if the relevant logs cannot be trusted or retrieved, MediNova may be unable to establish who accessed the record and what action was performed.

**7. Risk and impact:** Insufficient audit evidence could make investigations difficult, weaken accountability and reduce confidence in the protection of patient information. The assessment depends on verifying how access logging and log protection actually work.



**Related incident context (not proof of deficient logging):**

E-029 records a patient's report that they could see another patient's journal. E-030 records an oral statement from an unidentified supplier representative that EHR logs showed content for a user that did not match the person's identity during 07:50–08:10.

Neither entry establishes that access logs are missing or incomplete. The underlying logs and written confirmation have not been reviewed.
