# Threes! Game

A browser-based clone of the Threes puzzle game, built with Next.js 14 (App Router), TypeScript, Tailwind CSS, and styled-components.

## Cursor Cloud specific instructions

- **Tech stack:** Next.js 14.1.4, React 18, TypeScript, Tailwind CSS, styled-components, canvas-confetti
- **Package manager:** npm (lockfile: `package-lock.json`)
- **Dev server:** `npm run dev` → http://localhost:3000
- **Lint:** `npm run lint` (ESLint with `next/core-web-vitals`; one pre-existing `react-hooks/exhaustive-deps` warning in `page.tsx` is expected)
- **Build:** `npm run build`
- **No automated tests** are configured in this repo (no test framework in dependencies).
- **No backend, database, or external services** required — purely client-side app.
- **No `.env` files** needed.
- The game is fully playable with arrow keys in the browser. Tiles combine per Threes rules (1+2=3, 3+3=6, 6+6=12, etc.).
