# Job Hunter Dashboard & Jarvis Assistant

## Overview
**Job Hunter HQ (Dashboard)** and **Jarvis** work together as a personal job-search workflow and voice-assisted workspace.

In plain terms:
- **Job Hunter Dashboard (HQ)** helps organize job opportunities, track application and follow-up stages, keep cleared or skipped roles separate so your active board stays focused, and run scheduled maintenance safely.
- **Jarvis** acts as a desktop and voice companion for checking status updates, managing voice-triggered interactions, and keeping the interface responsive without unnecessary background strain.

Together, the system is designed to reduce manual tracking, prevent accidental actions, and keep daily routines predictable.

---

## How the System Works
1. **Opportunity Tracking & Status Stages:** Job leads move through clear stages—from initial outreach and follow-ups (`Day-4 Due`, `Send Follow-up`, `Followed Up`) to responses and outcomes (`Replied`, `Ongoing`, `Closed-Won`, `No Reply`), while skipped or non-relevant items can be moved to a cleared view so active leads remain easy to review.
2. **Scheduled Automation & Safeguards:** Routine checks, follow-up reminders, and periodic cleanup run on a predictable schedule with built-in guardrails (such as rate limits, confirmation checks, and backup-before-cleanup steps) so changes stay controlled and reversible.
3. **Voice & Interface Experience:** Users can interact through a visual dashboard and voice controls, with voice verification to help ensure commands come from the intended speaker, quiet hours for calmer evenings, and performance optimizations so the display stays smooth.

---

## Update Timeline

### Phase 1 — Core Dashboard & Status Workflow Alignment
- Aligned status options, follow-up stages, and cleared-lead tracking so active lead counts and pipeline views stay accurate and consistent.
- Added scheduled cleanup and safeguard rules so routine maintenance runs reliably without disrupting active records.

### Phase 2 — Action Safeguards & Clearer Guidance
- Added request validation, rate-limit protection, and clearer status alerts when an immediate action cannot run right away.
- Improved follow-up guidance for platforms that require manual sending rather than direct email.

### Phase 3 — Interface & Performance Optimization ("Cool / Smooth Mode")
- Reduced unnecessary animation redraws and background rendering load in the Jarvis voice display (HUD) so visuals stay smooth while keeping resource usage low.
- Added automated visual/performance checks to prevent regressions in display smoothness.

### Phase 4 — Voice Lock Precision & Mic-Specific Matching
- Refined speaker/voice verification so voice checks match using the active microphone's own voice profile, with a minimum match line on every profile.
- Job-status read-outs now require a verified voice, and "Hey Siri" requests are left to Siri.
- Added clearer status logging and verification checks to confirm authorized commands work smoothly while unauthorized voice requests are declined.

---

## Privacy & Public Repository Notes
- This public documentation describes the system's purpose, workflow, and milestone history at a high level.
- Personal records, credentials, API keys, environment-specific configurations, and private operational logs are excluded from public documentation and kept private.
