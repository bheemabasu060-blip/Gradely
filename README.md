# Gradely — Your Academic Performance, Simplified.

Gradely is a student academic performance tracking web application built with **React, Vite, Tailwind CSS, Recharts, Express.js, and Supabase**. Students manually upload official university result screenshots (no automated scraping or CAPTCHA bypassing), review and verify OCR-extracted marks, calculate regulation-accurate SGPA and CGPA, and track academic progress across semesters.

## Setup

1. **Install dependencies**:
   ```bash
   npm --prefix server install
   npm --prefix client install
   ```
2. **Configure environment variables**:
   Copy `.env.example` to `.env` (and `client/.env` if needed for Vite) and fill in your Supabase and OCR credentials.
3. **Run Supabase SQL migration**:
   Execute `database/migrations/001_initial_schema.sql` in your Supabase SQL Editor.
4. **Start development servers**:
   ```bash
   npm run dev:server
   npm run dev:client
   ```
5. **Run tests, lint, and build**:
   ```bash
   npm test
   npm run lint
   npm run build
   ```
