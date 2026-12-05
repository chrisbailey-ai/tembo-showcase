# Tembo

Tembo turns scattered, free public datasets into one map of qualified leads for commercial and industrial solar PV and battery storage.

It is Winfield Energy UK’s internal prospecting map: public data, visualised in one place, so a salesperson can see which factories, warehouses and industrial sites are worth a conversation. Rooftop solar is the first step. Sites that use more electricity than the roof can generate are also candidates for ground-mount or private-wire solar, with or without a battery.

The live app is at [tembo.winfield-energy.co.uk](https://tembo.winfield-energy.co.uk). It is a company workspace: visitors see a sign-in page, and only authorised Winfield Google accounts can open the map.

## The problem

High-energy industrial sites are listed across many free public registers — Climate Change Agreements, environmental permits, Companies House, ownership filings, building outlines, energy certificates and solar-yield data. None of those sources, on their own, tell you which site is a going concern, whether the roof can take a useful array, or whether demand is bigger than the roof. Tembo puts those records on one map and one list, so qualification starts from evidence rather than from a spreadsheet trawl.

## What it does

- Search a UK postcode or address and scan the current map window for rooftops and named businesses.
- Work a UK **Heavy users** list of known energy-intensive sites, filter by country, and open a site on the map.
- See Companies House status, a Japanese-ownership “lead to check”, and a short sales approach built from the facts already on the row.
- Check a roof outline, estimate solar yield from PVGIS regional figures, and model half-hourly supply and demand, including a battery if needed.
- Rank saved Wales sites by how far yearly electricity use sits beyond what the phase-1 roof can generate, then by energy intensity.
- Score a prospect against an ideal-customer profile (capacity, demand, sector, tenure, solar headroom and evidence quality), without inventing missing figures.

A qualified lead, in this product, is a high-energy business that appears to be a going concern. Energy use and intensity matter more than a simple roof-size cut-off. Japanese ownership is a ranking priority, not a confirmed parent, because a UK holding company can hide the ultimate owner.

## Key features

**Prospecting map.** Satellite imagery, rooftop outlines and a postcode search. A scan of the current view estimates usable roof area and solar capacity. OpenStreetMap supplies building footprints, named businesses and existing-solar tags. Occupant matches say whether the name sits inside the building or only nearby, so a high-street neighbour is not treated as the factory on the roof.

**UK Heavy users list.** 3,443 sites across England, Wales and Scotland, drawn from Climate Change Agreements and Natural Resources Wales industrial permits. Each row has a nation badge, a country filter (All, Wales, England, Scotland), search by operator, site or postcode, and views for Japanese leads to check and companies that are not shown as a going concern. Japanese leads are listed first, then sites on both registers. You can check one roof at a time and open the postcode on the map.

**Companies House status.** Operators are matched to a free basic-company-data snapshot (4 December 2026) of 2,177 live companies. 3,217 of the 3,443 rows now show a status (3,200 Active, 9 In Administration, 4 Liquidation, 4 Active — Proposal to Strike off). The remaining 226 stay **Not checked** when the name is not a clear unique match. Dissolved companies are not in this snapshot, so a missing name is not treated as dissolved. The list is honest about what the register does not show: it is not a meter reading, and it does not show cashflow.

**Japanese-owned lead ranking.** A “lead to check” is raised when the Companies House persons-with-significant-control snapshot lists a corporate owner registered in Japan, or when the name appears in the 2022 JETRO Wales report. A company number, when matched, is used as well as the name. This is a prompt to investigate, not confirmation of a Japanese parent.

**Wales ranked list.** For sites already saved from the map, the list sorts by the gap between estimated yearly electricity use and what the roof can generate, then by energy intensity (kWh per m²). Demand estimates are labelled as estimates, from floor area or EPC floor area multiplied by DESNZ sector intensity, unless a meter reading is supplied.

**Solar yield and half-hourly modelling.** Regional PVGIS specific-yield figures (for example about 1,025 kWh/kWp in South and Mid Wales, lower further north) drive annual generation. A behind-the-meter model runs a 48-period day, with optional battery charge and discharge, monthly PVGIS seasonality, self-consumption and a simple 25-year cashflow. Half-hourly data can be uploaded as a CSV, inferred from an annual electricity spend, or started from sample industrial profiles (manufacturing, cold storage, logistics).

**Existing solar and site checks.** A visual or OSM-tagged solar check stops the model treating a full roof as empty. Optional Land Registry and planning lookups can be run for a specific site when title or constraints would change the qualification.

## Data sources

Everything below is free and public. Tembo does not invent turnover, profit, cash or employee counts from these sources.

| Source | What Tembo uses it for |
| --- | --- |
| Climate Change Agreements (UK government) | Known heavy energy users, with a sector label |
| Natural Resources Wales environmental permits | Welsh industrial sites and permitted activities |
| Companies House basic company data (free snapshot) | Company status on the Heavy users list |
| Companies House PSC snapshot | Corporate owners registered in Japan |
| 2022 JETRO Wales report | Named Japanese companies in Wales, as a lead to check |
| Companies House Public Data API | Optional live profile: status, SIC codes, overdue accounts, insolvency flag — not accounts figures |
| postcodes.io | Country and location for a UK postcode |
| OpenStreetMap / Overpass | Building outlines, named businesses, existing-solar tags |
| EPC certificates | Floor area, when present, for a demand estimate |
| DESNZ sector energy-intensity figures | Estimated yearly electricity use (always labelled as an estimate) |
| EU PVGIS | Regional solar yield and monthly generation shape |

## Architecture and stack

- **App:** React 19, TypeScript, Vite and Tailwind CSS, with an Express server.
- **Hosting and login:** Firebase Hosting at the custom domain above, Google sign-in for authorised company accounts, and Firestore for the shared workspace.
- **Maps:** Google Maps and Leaflet, with OpenStreetMap building data.
- **Quality:** TypeScript checks and a Node test suite run in the repo (`npm test` and `tsc`).
- **Release:** a GitHub Actions workflow publishes the website to Firebase when changes are merged to `main`.

The private source repository is [chrisbailey-ai/Tembo.winfield-energy.co.uk](https://github.com/chrisbailey-ai/Tembo.winfield-energy.co.uk). This showcase does not include the source, configuration or keys.

## How it evolved

The first version is a public Grok app, [Prospect desk](https://weukprospector.grok.me). It opens without a login, on a satellite map that loads [SA12 7AX](https://weukprospector.grok.me) in Neath Port Talbot first. You search a postcode, park or address, scan the current map window, and filter roofs by a minimum layout size (200 kW or 500 kW). “Layout rules” take a metre off the edges, hold back a share of the roof for rooflights and plant, and can leave north slopes empty, then keep roofs that still clear the filter. Named buildings appear in the list — on a first load of SA12 7AX these included the Intertissue paper mill, MM Engineering, Alfaplas, Ecolab and Montagne Jeunesse — with a footprint, a layout estimate in kW, a short score, and a site card. The map uses Esri imagery and OpenStreetMap building outlines. A note on the screen said PVGIS was not in yet, and that a load figure is a guess from the floor plate.

Tembo is the later, full app on Firebase: the same idea, taken from a South Wales roof scanner to a UK-wide map and qualification workspace, with the Heavy users registers, Companies House status, Japanese-ownership flags, PVGIS yield and half-hourly energy modelling, behind a company Google sign-in.

## How it was built

Chris Bailey, Head of Business Development at Winfield Energy UK, is new to writing code. He described the product in plain English — what a qualified lead is, what should appear on the map and on each card, and what must not be invented — and AI coding agents implemented it in the private repository. He reviews the pull requests, merges to `main`, and GitHub Actions publishes the website.

## Screenshots

The live Tembo map, Heavy users list and site cards sit behind company Google sign-in, so this showcase includes the public sign-in page and the earlier Grok prototype, which opens without a login.

**Tembo sign-in** (the live app at [tembo.winfield-energy.co.uk](https://tembo.winfield-energy.co.uk))

![Tembo workspace sign-in page](screenshots/01-tembo-signin.png)

**Prospect desk** (the earlier Grok prototype at [weukprospector.grok.me](https://weukprospector.grok.me)), showing the SA12 7AX map, the 200 kW layout filter, and a public site card for the Intertissue paper mill. The pipeline tab was not opened.

![Prospect desk prototype, SA12 7AX, Intertissue paper mill](screenshots/02-prospect-desk.png)

## What’s next

The next work is to automate more of the qualification, so a long Heavy users list can be sorted without opening every row by hand:

- Pull published company finances from the free Companies House accounts data (turnover, profit, cash, staff, net assets) and add a “Sort by” control for those metrics.
- Flag closure and insolvency risk from official notices.
- Roll the public facts into an overall lead score.

Figures will only be shown when they are in the filing. Missing values stay missing.

---

Built for Winfield Energy UK. For consideration as evidence of product work: a salesperson described a qualification problem in plain language, and the result is a working internal map on a company domain, fed only by free public data.
