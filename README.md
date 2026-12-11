# Teen Compass: AI life-skills lessons for teenagers

A web app that teaches everyday life skills to teenagers. Pick a skill, and the app asks Google's Gemini model to write a short lesson for a teenager, with review questions and one real-life challenge to try.

Built with Next.js, TypeScript, Tailwind CSS and Genkit (Google's toolkit for calling Gemini). It was first made in Firebase Studio.

<a href="https://studio.firebase.google.com/import?url=https%3A%2F%2Fgithub.com%2FSneha2003V%2Fteen-compass">
  <img
    height="32"
    alt="Continue in Firebase Studio"
    src="https://cdn.firebasestudio.dev/btn/continue_bright_32.svg">
</a>

## What it does

- **Dashboard** (`/`): 9 skills to choose from: Cooking Basics, Budgeting, Filing Taxes, Job Searching, First Aid, Legal Rights, Emotional Intelligence, Digital Safety, Time Management.
- **Lesson page** (`/lessons/<skill>`): Gemini writes a fresh lesson each time the page opens. It returns a title, the lesson text, 3 to 5 review questions and a daily challenge. If the AI call fails, the page shows a friendly error.
- **Review and challenge**: you step through the questions one by one (a progress bar shows how far you are), then see the challenge and mark it done. Small "+XP" messages pop up along the way.
- **Profile** (`/profile`) and **Achievements** (`/achievements`): level, XP and badges for each skill.

## How the code is laid out

| File | What it does |
|---|---|
| `src/lib/topics.ts` | The 9 skills: title, short description, icon and example situations that the AI should use. |
| `src/app/page.tsx` | Dashboard with one card per skill. |
| `src/app/lessons/[slug]/page.tsx` | Lesson page. Runs on the server, calls `generateLesson()`, and splits the text into headings and paragraphs. |
| `src/components/lesson-interactive.tsx` | The review questions → challenge → "Lesson complete" steps. |
| `src/ai/flows/generate-lesson.ts` | The main AI flow. Sends the skill, age, place and example situations to Gemini and gets back `{ title, content, quizQuestions, dailyChallenge }`, checked with a Zod schema. |
| `src/ai/flows/daily-challenge.ts` | AI flow that writes a daily challenge from lesson text. Not used by any page yet. |
| `src/ai/flows/adapt-scenario.ts` | AI flow that rewrites a situation to fit a teenager's town and age. Not used by any page yet. |
| `src/ai/genkit.ts` | Sets up Genkit with the `gemini-2.0-flash` model. |
| `src/app/profile/page.tsx`, `src/app/achievements/page.tsx` | Profile and badge pages. |
| `src/components/app-sidebar.tsx`, `app-header.tsx` | Side menu and page headings. |
| `src/components/ui/` | Ready-made UI parts from shadcn/ui. |
| `docs/blueprint.md` | The first idea and style notes for the app. |

How a lesson is made:

```
You open /lessons/budgeting → the server looks up the skill in topics.ts
→ generateLesson() sends a prompt to Gemini (age 16, place, example situations)
→ Gemini answers { title, content, quizQuestions, dailyChallenge }
→ the page shows the lesson, then the review questions and the challenge
```

## How to run it

You need Node.js 20 and a Gemini API key (you can get one from Google AI Studio).

```bash
npm install
echo "GEMINI_API_KEY=your-key-here" > .env
npm run dev
```

Then open http://localhost:9002.

Other commands:

- `npm run build`: production build
- `npm run typecheck`: TypeScript check
- `npm run genkit:dev`: opens the Genkit developer UI, to test the three AI flows on their own

## Tech used

Next.js 15 (App Router, server components), React 18, TypeScript, Tailwind CSS, shadcn/ui (Radix UI), Genkit, Gemini 2.0 Flash, Zod, Firebase App Hosting settings (`apphosting.yaml`).

## Checks

- `.github/workflows/ci.yml`: builds the app and runs the type check on every push.
- `.github/workflows/security.yml`: `npm audit` and a secret scan (gitleaks).
- `PRODUCTION_CHECKLIST.md`: what is done and what is still open before this could go live.

## Known limits (good next steps)

- Age (16) and place (New York, USA) are fixed in the lesson page, so every lesson is written for the same person.
- The profile and achievements pages show sample data; XP and badges are not saved anywhere yet.
- The review questions are "read and click Next"; answers are not typed or marked yet.
- `daily-challenge.ts` and `adapt-scenario.ts` are written but not connected to a page.
- A new lesson is generated on every page visit, so each visit uses the Gemini quota.
- No tests yet. `npm audit` reports known problems in the installed packages.
