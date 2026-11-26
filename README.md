# RallyPoint

**Your next mission, mapped.** RallyPoint is a small, private-first transition
planner that helps Veterans turn a broad goal into manageable next steps and
finds official starting points for career, education, small business, and
wellbeing support.

## Run locally

Open `index.html` in a modern browser. There is no build step, account, API key,
or server. Plan steps and saved resources are stored in that browser's local
storage and are not sent to RallyPoint. A browser with storage disabled may not
keep changes after the page is closed.

## Deploy the live demo

The `main` branch is deployed to GitHub Pages by `.github/workflows/pages.yml`.
The live demo is <https://neymarkirupa.github.io/rallypoint-veterans-transition-planner/>.
The source is <https://github.com/neymarkirupa/rallypoint-veterans-transition-planner>.
The workflow publishes the site on every push to `main`.

## What works

- Choose a focus and get a practical starter checklist.
- Add, complete, and remove personal steps; progress updates as you go.
- Search and filter official resource links.
- Save useful resources on the current device.
- Print a copy of the current plan.
- Use the layout on mobile, keyboard, and screen reader.

## Demo walkthrough

1. Select **Find meaningful work**.
2. Mark the first suggested step complete and notice the progress indicator.
3. Add a personal step, such as “Update my portfolio.”
4. Filter resources to **Career**, save the USAJOBS resource, then search for
   “records.”
5. Use **Print my plan** to see a printer-friendly checklist.

## Data, safety, and scope

The app has no user accounts, analytics, backend, or external data collection.
It stores the plan only in browser local storage. Resource links go to public,
official starting points; users should check those organizations for current
details and eligibility. RallyPoint is not affiliated with or endorsed by the
Department of Veterans Affairs, does not determine eligibility, and is not
medical, legal, employment, or benefits advice. The Veterans Crisis Line link
is included as an official resource; for an immediate emergency, contact local
emergency services.

## Event submission checklist

The 305 Veterans Hackathon Devpost page lists **December 1, 2026 at 10:15 AM
GMT+5:30** as the submission deadline and says every project needs a Devpost
submission and a live demo. The public Devpost project is
<https://devpost.com/software/rallypoint-veterans-transition-planner>. The
hackathon submission is still a draft and has not been submitted. The
submitter name and contact email are entered, but the required school details
and final Rules/Terms attestation remain incomplete. Review the requirements
and complete the attestation only after reading the terms. The optional
MLH/Snowflake and Kaggle/Gemma prizes have separate requirements; this
prototype does not claim to use those tools.

## Files

- `index.html` — accessible single-page app
- `styles.css` — responsive visual design and print styling
- `app.js` — checklist, filters, saved links, and local persistence
- `DEVPOST_DRAFT.md` — copy-ready project description

Event page: <https://305veteransnov2026.devpost.com/>
