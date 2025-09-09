# Privacy Policy for AAV Literature Assistant (litmeta-api GPT)

**Effective date:** 2025-09-09

This GPT (the “Assistant”) is provided for internal testing and academic workflows (literature parsing, metadata look-ups). It does **not** collect, sell, or share personal information.

## 1. Data Handling
- **Ephemeral processing.** User prompts and responses are processed transiently to generate answers.
- **No local storage.** We do not build a user database. The Assistant itself does not persist user inputs.
- **Action calls.** When using Actions (e.g., PubMed / Crossref / our litmeta-api service), the Assistant sends the query text to those services to retrieve metadata.

## 2. Third-Party Services
- **PubMed (NCBI E-utilities)**
- **Crossref REST API**
- **Render.com** (hosting our minimal `litmeta-api` FastAPI bridge)

These services may log standard request metadata (e.g., IP address, timestamp) per their policies. Please refer to their official privacy policies.

## 3. Our Server (litmeta-api)
- Purpose: convert Assistant requests into PubMed/Crossref queries and return bibliographic metadata.
- Logs: standard access logs (timestamp, path, HTTP status) for reliability and abuse detection; **no deliberate storage of user-identifiable content.**
- Retention: short-term logs for debugging, then automatic rotation/removal.
- No ad tech or tracking cookies.

## 4. Security
- TLS is required for all endpoints.
- Least data principle: only the minimal query string necessary is sent to each provider.
- We will promptly investigate and mitigate any reported security concerns.

## 5. Children’s Privacy
This tool is intended for professional/academic use only and not directed to children.

## 6. Changes
We may update this policy; the “Effective date” will be revised. Material changes will be noted in the repo.

## 7. Contact
Questions or requests: **you@example.com**
