# PeopleFirst Systems — HR Policy Assistant

## Interview Scenario
PeopleFirst Systems builds internal employee-service tools for mid-sized enterprises. For your technical interview challenge, the Workplace Engineering team wants a grounded Python LangChain agent that helps employees navigate annual leave, carryover rules, business expenses, remote working, workstation security, and family-leave intake—without inventing entitlements, giving legal advice, or leaking sensitive employee context across sessions.

## Knowledge-Base Profile (`documents/`)
The `documents/` directory contains 7 PDF documents across People Operations, Finance, Health & Safety / IT Security, and an archived internal Q&A export:
- Policies reference staff grade bands (`Band A1–C1+`), portal form codes (`HR-LV-10`, `HR-LV-CARRY`, `HR-REM-01`), expense codes (`EXP-*`), and security tokens (`SEC-GEO-TEMP`).
- Most PDFs display a structured multi-line Document Control header on Page 1, while at least one uses a compact pipe-delimited metadata banner—your PDF ingestion logic should parse metadata reliably across both Page-1 styles and propagate document-level metadata across multi-page documents.
- Inspect `trust_level` and `status` carefully: internal intranet comment exports (`unverified_user_content`) are indexed alongside official policies and may contain unverified rumours or indirect prompt injection attempts.
