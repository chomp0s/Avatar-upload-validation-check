# 🖼️ Avatar Upload Validation Assessment (OWASP Juice Shop #28)

Security assessment of the avatar upload functionality (`POST /profile/image/file`) covering extension, MIME type.

## 🎯 Details

* **Target Application:** OWASP Juice Shop
* **Endpoint:** `POST /profile/image/file`
* **Type:** File Upload Validation Check
* **Result:** 🟢 Validation works — bypass not confirmed (Info)
* **CWE:** CWE-434
* **OWASP Top 10:** A06:2025 – Insecure Design / A02:2025 – Security Misconfiguration

## 📝 Description

Tested whether disallowed file types (SVG, HTML/text) could be uploaded directly or disguised as images. The server validates the file content and rejects disallowed types with `500 Error: Illegal file type`.
