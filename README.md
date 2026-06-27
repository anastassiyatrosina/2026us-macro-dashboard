# U.S. Macro Dashboard — Stagflation Watch (June 2026)

An interactive, single-file dashboard tracking the U.S. business cycle through the 2026 energy-price shock: inflation, the Fed's policy path, GDP, manufacturing activity, oil prices and consumer sentiment — all sourced from primary government and survey data.

**[View the live dashboard →](https://yourhandle.github.io/us-macro-dashboard/)** *(update this link after deploying — see below)*

![dashboard preview](preview.png) *(optional: add a screenshot here)*

## Why this project

Built to demonstrate the core toolkit of applied macro analysis:
- **Sourcing and reconciling primary data** from BLS, BEA, the Federal Reserve, ISM and the University of Michigan
- **Framing data through an economic lens** — a growth/inflation quadrant grounded in a simple macro framework, rather than just charting numbers
- **Being explicit about data limits** — e.g. using ISM's own PMI-to-GDP read-through as a growth proxy where official GDP hasn't been released yet, and flagging where a series (like the Fed funds path before Dec 2025) is reconstructed rather than official
- **Communicating findings** for a non-specialist audience, with the chart doing the explaining rather than dense text

## What's in it

| Section | What it shows |
|---|---|
| Growth/inflation quadrant | Where the economy sits today vs. trend growth and the Fed's 2% target |
| Prices & policy | Headline vs. core CPI; Fed funds rate path and the Fed's own year-end projection |
| Growth & the energy shock | Quarterly real GDP; WTI oil price through the conflict |
| Activity vs. sentiment | ISM Manufacturing PMI vs. University of Michigan consumer sentiment |
| Timeline | The five events that connect the data points |

## Data sources

- U.S. Bureau of Labor Statistics — [CPI](https://www.bls.gov/cpi/) and [Employment Situation](https://www.bls.gov/news.release/empsit.htm)
- U.S. Bureau of Economic Analysis — [GDP releases](https://www.bea.gov/data/gdp/gross-domestic-product)
- Federal Reserve — [FOMC statements & Summary of Economic Projections](https://www.federalreserve.gov/monetarypolicy/fomccalendars.htm)
- Institute for Supply Management — [Manufacturing PMI](https://www.ismworld.org/)
- University of Michigan — [Surveys of Consumers](http://www.sca.isr.umich.edu/)

Data was current as of June 27, 2026. Figures are hard-coded for portability — see "Making it live" below to pull fresh numbers.

## Tech

Plain HTML/CSS/JS, [Chart.js](https://www.chartjs.org/) for charts, no build step. Runs anywhere, including GitHub Pages, with zero dependencies beyond two CDN scripts.

## Publish it (so a recruiter can actually see it)

1. **Put it on GitHub.** Create a repo (e.g. `us-macro-dashboard`), add `index.html` and this `README.md`, commit, push.
2. **Turn on GitHub Pages.** Repo → Settings → Pages → Deploy from branch → `main` / root. You'll get a live URL like `yourhandle.github.io/us-macro-dashboard`. Update the link at the top of this README.
3. **Pin the repo** on your GitHub profile so it's the first thing visitors see.
4. **Post about it on LinkedIn.** A short post — what the chart shows, why you built it, the live link — gets you more visibility with recruiters than the repo alone. Tag it with your target role (e.g. "economic analyst," "data analyst," "research associate").
5. **Add it to your resume** as a line under Projects, e.g.:
   > *U.S. Macro Dashboard* — Built and published an interactive dashboard tracking U.S. inflation, Fed policy and growth through a 2026 oil-price shock, sourcing data from BLS/BEA/Federal Reserve and framing it through a growth–inflation (Phillips-curve-style) lens. [Python/HTML/Chart.js — live link]

## Making it live (optional upgrade)

Right now the numbers are hard-coded for reliability and portability. To make it self-updating:
- Pull CPI/unemployment from the [BLS public API](https://www.bls.gov/developers/) (free, no key for basic use)
- Pull GDP/Fed funds from the [FRED API](https://fred.stlouisfed.org/docs/api/fred/) (free API key)
- Replace the hard-coded arrays in the `<script>` block with a small `fetch()` call on page load

That's a natural "v2" to mention in an interview: it shows you can go from a static analysis to a live data pipeline.

## Customize before publishing

Search the file for:
- `Your Name · Economist` → your name/title
- `github.com/yourhandle` and `linkedin.com/in/yourhandle` → your actual links
