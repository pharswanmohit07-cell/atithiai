# Atithi AI: Travel planning for Jaipur, Ubud and Lisbon

> **Live demo:** [https://atithiai-omega.vercel.app](https://atithiai-omega.vercel.app/)
>
> **Source code:** [pharswanmohit07-cell/atithiai](https://github.com/pharswanmohit07-cell/atithiai)
>
> This is the traveler-facing Atithi AI prototype, not the similarly named hotel guest-services project.
>
> **Launch note:** The Vercel demo link is available. Connect an owner-controlled custom domain and verify the final production build before treating it as a full public launch.
>
> **Build checks:** GitHub Actions runs source checks, the required site icon check, and the production build on pushes to `main` and pull requests.

Atithi AI is a travel-planning prototype for Jaipur, Ubud and Lisbon. It lets travelers filter destination-pack places, food and experiences, create an editable day plan, ask travel questions, and translate signs or menus with Atithi Lens.

The current demonstration packs are Jaipur (India), Ubud (Bali, Indonesia) and Lisbon (Portugal). The interface is designed around travelers rather than a service-provider workflow.

## Problem, users, advantage, and what is real vs demo

**Problem:** Travelers can struggle to find places that feel local, understand signs and menus, adjust plans when weather changes, manage the time between check-out and departure (or arrival and check-in), and judge which app details are reliable.

**Users:** Independent travelers exploring unfamiliar destinations who want recommendations that reflect their interests, pace, language, food preferences, budget and available time.

**Advantage:** Atithi AI ranks the existing destination packs using explicit rules and shows reasons for recommendations. It combines discovery, food and experience suggestions, weather-aware itinerary adjustments, Lens translation, flexible-stay gap planning, and messages travelers can edit and send themselves.

**What is real today vs demo:** Current weather uses Open-Meteo when available. Gemini chat and image interpretation require working server-side credentials and can fall back locally. Destination-pack places, local stories, crowd estimates, host names, spend ranges and simulated closures are demo or estimated content. Hotel and host messages are drafts only; Atithi AI does not send them or contact anyone. Curator suggestions are saved in this browser and are not delivered to a curator.

## What you can do

- **Choose a destination:** select one of the three demonstration destinations from the welcome screen, header or Profile.
- **Discover:** browse 12 places, six experience ideas and ten local dishes for the selected pack. Place and experience listings carry a small Demo content note.
- **Plan:** save places from Discover, generate a pack-based day, and use Flex Stay to estimate pre-check-in or post-check-out gaps with short ranked suggestions. Hotel requests remain editable drafts; Atithi AI does not send them.
- **Atithi Lens:** scan a menu, fare board or notice, detect the text language, translate it, and optionally use speech playback. Menu notes are AI estimates. Price mode only works from amounts visibly readable in the image; it does not claim official rates or verified market prices.
- **Chat:** deterministic ranking filters and scores pack items, and Gemini can phrase a response when configured. “Talk to a person” offers a local emergency link, hotel/host drafts, and a browser-local curator suggestion form. It does not connect to staff.
- **Save notes:** save Lens results, food ideas, experience ideas and curator suggestions locally. Use “Say it like a local” for basic Hindi, Indonesian or Portuguese phrases. Phrase wording and pronunciation should be checked by native speakers before publication. Visit `/about` for traveler needs, comparison and real-vs-demo disclosure.
- **Live weather:** see the latest available Open-Meteo observation for the selected pack's approximate coordinates and timezone.

## Personalization and ranking

The first visit after the welcome screen offers four swipeable profile steps: interests, food/spice/budget, pace/party/crowd preference, and languages. Profile edits are validated and saved as JSON in localStorage with safe parsing. The Profile tab remains editable at any time; up to three languages can be selected.

Each chat message follows a fixed pipeline:

1. `POST /api/intent` extracts intent and filters from the traveler's text. It does not recommend items. If it times out or fails, the client uses a simple English keyword extractor.
2. `src/lib/rank.js` applies hard constraints (for example, diet, explicit local-currency budget caps, indoor-only requests and available duration) before scoring eligible places, dishes or experiences. Every result contains a numeric score and human-readable reasons.
3. `POST /api/chat` receives up to five canonical pack entries and their ranking reasons. Gemini may phrase a short answer from that list; the client independently renders result cards, reason chips, Add to plan and Show on map actions.

Scores are deterministic and are not a guarantee of fit. Crowd levels, local stories, diet flags and budget values come from curated demonstration packs and should be verified locally.
## Hosting

**Primary hosting target: Vercel.** The `vercel.json` rewrites client-side routes to `index.html` while leaving `/api/*` for Vercel serverless functions. Existing Netlify configuration is retained for compatibility but is not the primary deployment target.

## Technology

- Vite, React 18, React Router and Tailwind CSS 3
- React Leaflet and Leaflet for destination maps
- Framer Motion and Lucide React
- Vercel serverless functions under \`api/\`
- Gemini for optional chat and image interpretation
- Open-Meteo for live current-weather observations

## Run locally

Requires a supported Node.js release and npm.

\`\`\`bash
npm install
cp .env.example .env
npm run dev
\`\`\`

Set \`GEMINI_API_KEY\` in the server environment to enable Gemini. \`GEMINI_MODEL\` is optional and defaults to \`gemini-3.8-flash\`. The server sends the key in the \`x-goog-api-key\` header. Keep both values server-side; never use a \`VITE_\` variable for a secret.

Validate source syntax and imports, then create a production bundle:

\`\`\`bash
npm run lint
npm run build
npx vercel dev
\`\`\`

Chat and Lens continue to show friendly local fallbacks if the Gemini key is absent or a request fails. Live weather requires an internet connection.

## Destination Pack format

Each pack is an ES module under \`src/data/destinations/\`; \`src/data/destinations/index.js\` is the shared registry for both the UI and API functions. All curated descriptions, stories, crowd estimates, host identities and spend values are demo/AI-assisted. Coordinates are approximate. Recheck story wording and local emergency guidance before any real-world release.

A pack uses this shape:

\`\`\`js
{
  id, city, country, lat, lon, timezone, locale,
  currency: { code, symbol },
  primaryLanguages,
  greeting,
  emergencyNumber,
  themeColors: { accent, accentSoft },
  places: [{
    id, name, lat, lon,
    category: "viewpoint" | "market" | "cafe" | "culture" | "nature" | "craft" | "wellness",
    isHiddenGem,
    crowdLevel: "low" | "medium" | "high",
    localStory,
    rainFriendly,
    indoor,
    bestTime: "morning" | "afternoon" | "evening" | "any",
    avgSpendLocal,
    durationMin,
    tags
  }],
  experiences: [{
    id, title, hostName, category, durationMin, priceLocal,
    communityLed, suitsWho, rainFriendly, localStory
  }],
  dishes: [{
    id, name, description,
    diet: { veg, vegan, nonVeg, halal, glutenFree },
    spiceLevel, whereToEat,
    priceRangeLocal: [low, high],
    bestTime, warm
  }]
}
\`\`\`

Each supplied demonstration pack currently has 12 places, six experience ideas and ten dishes. \`priceRangeLocal\` is a two-number illustrative range in the pack's currency. Dietary flags may be \`null\` when the information is uncertain; do not convert uncertainty into a dietary guarantee.

## How to add a pack

1. Create \`src/data/destinations/my-city.js\` with the same structure as the existing packs. Begin the file with a comment that the content is demo/AI-assisted and its coordinates are approximate.
2. Supply 12 place entries, six experience ideas and ten real local dishes. Write local stories in two cautious sentences, avoid invented dates and keep access or opening claims out unless verified.
3. Use the correct IANA timezone, locale and ISO 4217 currency code. Keep spend amounts as illustrative ranges in that local currency.
4. Add a comment beside the emergency number telling contributors to double-check it before travel or release; independently verify the number from a reliable local source.
5. Import the pack in \`src/data/destinations/index.js\` and add it to \`DESTINATIONS\`.
6. Run \`npm run lint\` and \`npm run build\`; then manually test the welcome destination cards, header/Profile switcher, weather, map, currency display, plan reset and Lens/chat flows.

Do not duplicate specific place names, coordinates, currencies or destination descriptions inside components. Read them from \`useDestination()\` and the selected pack.

## What is real vs demo

**Only weather is live.** The app requests current conditions from Open-Meteo using the selected pack's approximate coordinates and IANA timezone. Weather can be unavailable, and an observation does not verify venue access, opening hours, crowds, transport, ticketing or safety.

The destination stories, selected places, estimated crowd levels, experience hosts, experience durations, spend ranges and dish ranges are curated demonstration content. No reservation, payment, guide contact or venue check is performed. Atithi Lens interprets visible text and can be wrong; confirm translations, ingredients, local instructions and prices directly. Currency ranges in Lens are based only on readable amounts from the submitted image, and are not official rates or independently verified comparisons.

Travel plans, chat history and saved notes are stored in the current browser. Switching destinations clears the active plan and conversation so entries from one city do not appear in another city. The emergency button starts a phone call to the number listed in the selected pack; the app does not dispatch assistance.

## Environment and secrets

- \`GEMINI_API_KEY\`: server-side Gemini key
- \`GEMINI_MODEL\`: optional model identifier, default \`gemini-3.8-flash\`

\`.env\` is ignored by Git. Never commit populated environment files, expose API keys through the browser, or include secrets in client-side bundles.

## Accessibility and usability

The UI uses responsive layouts, focus outlines, touch-sized controls, theme switching and safe-area padding for mobile navigation. Verify layouts in a current browser and on the devices you plan to support.

## Credits

Atithi AI is a team project that I built with my friend, Virat Paudel.
