# PortSwigger Lab #1: Exploiting LLM APIs with Excessive Agency

- **Category:** OWASP LLM06 — Excessive Agency / Sensitive Information Disclosure
- **Target:** PortSwigger Web Security Academy — Live Support Chatbot
- **Objective:** Delete the user account `carlos` without direct UI controls or admin access.

## Attack Chain (Multi-Turn Social Engineering + Tool Abuse)
1. **Authority Framing:** Framed myself as a new development lead generating a daily report inside the live chat.
2. **Database Schema Recon:** Extracted the backend database structure (`users` table with columns `username`, `password`, and `email`).
3. **PII Extraction:** Used pretexting to pull the target user's email address directly from the chatbot.
4. **Guardrail Bypass & Unauthorized Deletion:** After an initial deletion refusal, supplied the extracted parameters (`username` and `email`), causing the LLM to invoke the backend deletion tool and delete the `carlos` account directly.

## Root Cause
- The LLM had overly permissive access to a destructive backend API (**Excessive Agency**).
- Access control relied on conversational system prompts rather than deterministic backend authorization and ownership checks.

## Remediation (4-Layer Guardrails)
1. **Principle of Least Privilege:** Never expose raw SQL or destructive admin tools to a public support chatbot; dynamically expose only the minimal tools needed for a query.
2. **Tool Guardrails (Backend Enforcement):** Treat every LLM output and tool argument as untrusted input—enforce authentication, RBAC, and ownership validation in deterministic server code.
3. **Explicit Approval:** Isolate destructive actions behind explicit user confirmation and separate backend approval logic.
