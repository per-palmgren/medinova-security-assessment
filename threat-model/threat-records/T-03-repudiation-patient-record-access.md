# Threat record T-03: Patient record access cannot be reliably traced

| Field | Record |
|---|---|
| **Threat ID** | T-03 |
| **Component or data flow** | Patient results viewing: DF-04–DF-07, involving the patient portal, EHR system and medical record database. |
| **STRIDE category** | Repudiation |
| **Threat scenario** | A user accesses a patient's medical record and later denies having viewed it. If access logs are missing or incomplete, MediNova may be unable to establish which user accessed which patient record. |
| **Attack path or prerequisite** | 1. A user accesses patient results through the patient portal and EHR system. 2. The system fails to record sufficient information about the access, such as the authenticated user identity, patient record and timestamp. 3. The user denies having accessed the record, and MediNova cannot reliably verify the activity. **Prerequisites:** access logging may be missing or incomplete (not confirmed, U-014); log ownership, retention and review procedures are unknown. |
| **Potential consequence** | MediNova may be unable to investigate unauthorised access or establish who viewed a patient's information. This can delay incident investigations, make accountability difficult and reduce trust in the organisation's ability to protect patient data. |
| **Proposed control** | Record every patient record access with the authenticated user identity, patient record identifier, timestamp and action. Protect logs against unauthorised modification or deletion, restrict access to them and review suspicious activity regularly. |
| **Assumptions and unknowns** | Unknown: whether every patient record view is logged (U-014); how long logs are retained; who owns and reviews the logs; whether logs can be changed or deleted; whether the recent reported incident can be traced to a specific account and patient record. |
