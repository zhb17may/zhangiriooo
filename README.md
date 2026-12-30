# Zhangiriooo — NUET math prep

Independent study tool, not affiliated with Nazarbayev University.

## Run
Needs Node.js 22.12 or newer.

    npm install
    npm run dev        # http://localhost:5173
    npm run build      # type check + production build in dist/

## Contents
- `src/data/syllabus.ts` — 4 domains, 25 topics with formulas and traps
- `src/data/questions/` — 80 original MCQs (20 per domain), Easy → Hard
- `src/services/authStorage.ts` — accounts and progress behind an `AuthStorage` interface
- `src/services/aiTutor.ts` — remote tutor (optional) with offline fallback
- `npx tsx scripts/verify-answers.ts` — recompute and check the answer key

## Before going public
- Accounts live in one browser's localStorage. There is no sync, password reset or real security.
  For that, implement `AuthStorage` with Supabase Auth and a table for `UserData`.
- Do not ship a secret in `VITE_AI_API_KEY`; proxy AI requests through your own server.
- The offline tutor uses the stored hints and steps and checks arithmetic only.
