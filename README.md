# Healthcare Claims Investigation Agent — Phase 1 Synthetic Dataset

This is a synthetic starter dataset for a personal/hackathon project.
It is NOT real patient data and must not be used for real healthcare decisions.

## Contents

- patients.csv — 10 synthetic patients
- providers.csv — 5 synthetic providers
- claims.csv — 10 synthetic claims
- policies/ — 3 synthetic medical policy documents
- clinical_notes/ — 10 synthetic clinical notes
- denial_letters/ — 10 synthetic denial letters

## Relationships

CLAIM_ID -> PATIENT_ID -> clinical_notes/PATIENT_ID.txt
CLAIM_ID -> POLICY_ID -> policies/POLICY_ID.txt
CLAIM_ID -> provider -> providers.csv
CLAIM_ID -> denial_letters/CLAIM_ID.txt

## Test Cases

C1001: Missing diagnostic evidence
C1002: Missing prior treatment history
C1003: Missing prior authorization
C1004: Diagnosis/policy mismatch
C1005: Procedure not covered for diagnosis
C1006: Possible duplicate claim
C1007: Procedure coding mismatch
C1008: Missing clinical diagnostic report
C1009: Medical necessity not established
C1010: Potentially inconsistent denial — all listed Policy P001 clinical requirements appear to be satisfied

## Suggested first CoCo CLI investigation

Investigate Claim C1001.

1. Retrieve claim details.
2. Identify the applicable policy.
3. Read the denial letter.
4. Retrieve the patient's clinical note.
5. Compare available evidence against policy requirements.
6. Explain why the claim was denied.
7. Identify missing evidence.
8. Recommend the next action.

Then test C1010 and ask whether the denial appears consistent with the policy and clinical documentation.

## Suggested Snowflake tables

PATIENTS
PROVIDERS
CLAIMS

Keep policy documents, clinical notes, and denial letters as document/RAG sources or stage them in Snowflake as appropriate for your CoCo CLI architecture.

## Important

This dataset is intentionally simplified for development and demonstration. The policy language, diagnoses, procedures, and patient records are fictional.
