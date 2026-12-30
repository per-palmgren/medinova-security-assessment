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
