# Task 4 - Security & Encryption Report

## Objectives
- Implement least-privilege IAM access.
- Apply secure storage policies.
- Enable encryption for S3 using KMS.

---

## IAM Setup
- **Policy**: `secure_readonly_policy.json`
  - Grants only `s3:ListBucket` and `s3:GetObject` on bucket `codtech-intern-chaman2025-bucket`.
- **User**: `codtech-intern-chaman2025-uploader`
  - Attached with the above read-only policy.
- **EC2 Role**: Defined in `role-for-ec2.json`, granting S3 read-only access.

---

## KMS Encryption
- **KMS CMK** created with alias: `alias/codtech-chaman2025-kms`
- Applied as **default bucket encryption** for:
  - `codtech-intern-chaman2025-bucket`
- Ensures all uploaded objects are encrypted at rest with KMS.

---

## Screenshots
1. IAM policy creation
2. EC2 role attachment
3. KMS key in AWS Console
4. S3 bucket properties showing KMS encryption

---

## Security Principles Applied
- **Least Privilege**: Users/roles have only the exact permissions required.
- **Separation of Duties**: Different IAM entities for user uploads and EC2 reads.
- **Encryption at Rest**: All data in S3 encrypted with KMS CMK.
- **Auditability**: KMS key usage is logged in AWS CloudTrail.

---

## Conclusion
The setup provides:
- Controlled access through IAM policies.
- Strong encryption with AWS KMS.
- Compliance-ready architecture for secure cloud storage.
