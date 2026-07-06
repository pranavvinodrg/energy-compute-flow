# Energy Compute Flow Terminal

A Bloomberg-terminal-style map of the venture landscape between primary energy and AI compute built around the thesis that the AI buildout is a continuous physical process that turns electrons into tokens and heat. Every company sits somewhere on that flow. Whoever shortens the flow, physically, electrically, or organizationally, captures durable value.

The terminal maps 276 companies along the electron's journey: 01 Siting, Permits & Financing · 02 Generation & Site Power · 03 Grid Interconnect & Transmission · 04 Facility Power Conversion (800VDC) · 05 Rack & Board Power · 06 Transient Load Management · 07 Compute & Memory · 08 Interconnect & Networking · 09 Thermal & Water · 10 Physical Execution · 11 Compute Provisioning & Orchestration.

Why this exists:

Market maps in this space get rebuilt every time the binding constraint shifts, grid headroom one year, turbine order books the next, then transformers, electricians, water permits. The physical process never gets rebuilt: electrons must be generated, transmitted, converted, computed with, and their heat rejected, in that order, every time. Organizing the landscape by the electron's journey instead of by market category gives a taxonomy that doesn't go stale — and it matches how founders in this space actually describe what they do ("we convert voltage at the rack faster," "we move workloads to where the electrons are"), which is what makes it useful as a sourcing instrument, not just a reference. This terminal is the working map behind an active investment thesis on the energy-to-compute stack; it exists to build conviction, surface whitespace, and help founders building on this flow find themselves on it.

Using it:

◈ FLOW — click any stage for a full brief: what the stage is, key numbers, why it binds now, how the work is done today, pain points, where the opportunity is, analyst reading, news, and every company mapped to it.

☰ COMPANIES — the full table. Multi-select filters (combine stages, rounds, geographies), founded-year range, free-text search across names, descriptions, and investors. Star companies to build a watchlist (persists in your browser), filter to saved, export any view as CSV.

✦ NEWS — dated items grouped by month, filterable by stage, with an analyst-takes layer from SemiAnalysis, Nutty, Citrini Research, Irrational Analysis, Doomberg, Construction Physics, and others.

◇ OPEN CATEGORIES — the whitespace board: venture-shaped opportunities where the physical or economic logic implies companies should exist, but none are clearly named yet.

⌘ SOURCES — the tracked-feed list the terminal is refreshed against.

◈ QUERY TERMINAL (bottom right) — a chat interface over the data. Runs entirely in your browser, no API, no account. Try: canadian companies → of those, only seed → save all. Or brief stage 9, largest raises at stage 2, nuclear startups founded after 2023, analyst takes on 800vdc. Type help for everything it understands.

How it was built:

The terminal was built in Claude (Anthropic's Cowork mode), with research and engineering done in the same working sessions. The research layer runs on the Exa deep-research connector (MCP): parallel research agents fanned out across the eleven stages, reviewing roughly 1,800 sources across the sourcing sprints, with every candidate company re-verified against live URLs in a second pass — anything unverifiable was dropped rather than kept. The artifact itself is deliberately boring technology: a single self-contained HTML file with vanilla JavaScript, embedded JSON data, and no framework, no build step, and no backend, so it runs from a double-click and can be shared as a file. The query terminal is a deterministic intent parser over the embedded data — it feels conversational (context memory, refinements, follow-up suggestions) but makes zero API calls, so there is no compute cost and nothing leaves the browser. A scheduled Claude task scans the tracked sources weekly and proposes data patches, which are reviewed before being folded in.

Approach and sources:

Three rules govern the data. First, primary sources over aggregators: numbers are anchored to the analyst or filing that produced them (SemiAnalysis energy model, McKinsey's July 2025 permitting study, PJM's May 2026 reliability report, NVIDIA's engineering blog, FERC/ERCOT/PUCT dockets), not to whoever quoted them second. Second, dual-sourcing and dated verification: every company entry carries a last-verified date and, where possible, two independent sources; thinly-sourced claims are flagged in the entry itself. Third, asymmetric depth: coverage is deliberately deepest on the energy-heavy stages (1–6, 9–11) where the thesis concentrates, and honest about being lighter on compute silicon and networking (7–8), where other investors have deeper conviction.

Tracked source families (full list in the ⌘ SOURCES tab): analyst substacks (SemiAnalysis, Nutty, Citrini Research, Irrational Analysis, Doomberg, Construction Physics, Casey Handmer, Austin Vernon), industry press (Data Center Dynamics, Data Center Frontier, Latitude Media, Canary Media, Heatmap, Utility Dive), Canadian coverage (BetaKit, The Logic), regulatory and primary documents (FERC, ERCOT, PJM, DOE, NRC), standards bodies (NVIDIA developer blog, OCP, CXL Consortium, UALink, IEEE PES), and company disclosures.

Data notes:

Every company entry is dual-sourced where possible and carries a last-verified date. News items link to primary sources. The dataset is a point-in-time snapshot refreshed periodically; entries flagged as thinly sourced say so in their descriptions. Watchlists and custom sources are stored locally in your browser — nothing leaves your machine.

Running locally:

Download index copy.html and open it in any browser. It is fully self-contained, no server, no build step, no network required.

What's next:

1) Specter integration — stealth-company discovery keyed to the whitespace board: talent-flow signals (hyperscaler and Tesla/SpaceX departures pairing with utility and industrial veterans) mapped against the open categories, so empty seats on the map get watched, not just listed.
2) Deeper Canadian coverage — provincial utility dynamics (Hydro-Québec surplus, Ontario nuclear), and the Canadian entrants at every stage.
3) Funding-history timelines — per-company round histories and investor graphs, so the table shows trajectory, not just the latest round.
4) Hardened refresh pipeline — moving the weekly source scan from proposed patches toward a reviewed-but-automated data update, with a visible "last refreshed" per entry.
5) The thesis document — the long-form investment thesis this map supports, to be linked here when published.

Corrections and additions welcome via issues.

Nothing here is investment advice.
