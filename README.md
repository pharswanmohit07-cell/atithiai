# Atithi AI

Atithi AI is a travel-planning prototype for Jaipur, Ubud and Lisbon. Travelers can browse destination-pack places, food and experiences, build an editable day plan, ask travel questions, and use Atithi Lens to translate text from menus or notices.

This repository is a personal fork of the upstream Atithi AI project. It is not the upstream repository.

## Credits and contribution history

- **Original project and upstream:** [@viratpaudel](https://github.com/viratpaudel) — [viratpaudel/atithiai](https://github.com/viratpaudel/atithiai).
- **Fork work:** [@pharswanmohit07-cell](https://github.com/pharswanmohit07-cell).

The fork's default-branch Git history records 19 commits by `viratpaudel` and 44 by `pharswanmohit07-cell`, plus one GitHub Actions bot commit. Commit messages show Virat's work on the initial project files, React/Vite/Tailwind setup, initial documentation, and mobile demo controls. The fork history shows my later work on the premium travel interface, responsive layouts and image fallbacks, trip-state resilience, Gemini/serverless integration, lint/build checks, deployment configuration, and documentation. These counts describe Git commits, not a measurement of total effort.

## What the prototype includes

- Destination packs for Jaipur, Ubud and Lisbon.
- Discovery views for places, food and experience ideas.
- Editable day planning and locally saved travel notes.
- A chat flow that ranks items from the selected destination pack and can use Gemini to phrase an answer.
- Atithi Lens for text recognition/translation from a menu, sign or notice, with optional speech playback.
- Destination maps and current-weather observations from Open-Meteo.
- Profile preferences for interests, budget, pace, crowd preferences and languages.

Place descriptions, stories, crowd estimates, dietary notes and prices are demonstration content. Treat coordinates as approximate and verify local information independently. This is a prototype, not a guaranteed travel, safety, medical or emergency service.

## Technology

- React 18, Vite, React Router and Tailwind CSS
- React Leaflet and Leaflet
- Framer Motion and Lucide React
- Vercel serverless functions for API routes
- Gemini for optional chat and image interpretation
- Open-Meteo for weather observations

## Run locally

Requirements: a supported Node.js release and npm.

```bash
npm install
cp .env.example .env
```

Set the following variables in the server-side environment:

- `GEMINI_API_KEY` — required to enable Gemini-powered features.
- `GEMINI_MODEL` — optional model identifier; the application has a default.

Keep the API key on the server. Do not put it in a `VITE_` variable or commit a real `.env` file.

Start the Vite development server:

```bash
npm run dev
```

Run checks and create a production build:

```bash
npm run lint
npm run build
```

For local serverless API testing, use the Vercel development CLI:

```bash
npx vercel dev
```

Chat and Lens provide local fallback states when Gemini is unavailable. Live weather requires an internet connection.

## Demo

The repository metadata and previous README list [https://atithiai-omega.vercel.app/](https://atithiai-omega.vercel.app/). Its reachability was not independently confirmed during this portfolio review; check the deployment before sharing it as a working demo.

## Project status

This fork contains a functional travel-planning demonstration. Destination content is curated sample data, and some AI-assisted outputs are estimates. Before presenting it as a production service, review API-key handling, deployment secrets, data/privacy behavior, content accuracy, emergency information, and third-party asset licences.

