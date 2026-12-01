# CaseReady – Attorney Intake & Case Readiness

Structured client intake + automatic readiness scoring for solo attorneys.

**Live demo:** [https://casereadylegal.vercel.app](https://casereadylegal.vercel.app)

## Problem

Solo attorneys often receive incomplete client information and walk into consultations unprepared. CaseReady solves this by turning a simple secure link into a structured intake, readiness score, and professional report.

## Features

- Multi-step, case-type-specific intake forms (Personal Injury, Family Law, Immigration, Criminal Defense, Estate Planning)
- Automatic readiness scoring that flags missing documents and incomplete fields
- One-click professional PDF report generation
- Secure, no-login intake links that work on any device
- Embeddable JavaScript widget for lead capture
- Append-only audit log enforced by database triggers

## Tech Stack

- **Frontend:** Next.js (App Router), TypeScript, Tailwind CSS
- **Backend:** Next.js API routes
- **Database & Auth:** Supabase (Postgres + Row Level Security)
- **Storage:** Supabase Storage
- **PDF Generation:** jsPDF
- **Other:** Framer Motion (where used for interactions)

## Architecture Highlights

- Supabase schema designed with strict Row Level Security so each attorney can only access their own data
- Readiness-scoring engine written in pure TypeScript — easy to extend with new case types and rules
- File uploads handled securely through Supabase Storage
- Clear separation between intake data, scoring logic, and report generation

## Key Implementation Details

- Multi-step form flow with validation and conditional fields based on case type
- Real-time readiness score that updates as the user fills the form or uploads documents
- PDF report that mirrors the submitted data and selected case-type template
- Debugged and resolved Tailwind v4 compatibility issues (downgraded cleanly to v3) and database schema mismatches

## Running Locally

```bash
git clone https://github.com/GeneralTammy/attorney-intake-mvp.git
cd attorney-intake-mvp
npm install
npm run dev
