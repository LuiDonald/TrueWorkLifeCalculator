# True Work Life Calculator

**Try it live: [trueworklifecalculator.pages.dev](https://trueworklifecalculator.pages.dev/)**

A bigger paycheck can still be a pay cut — because money is renewable and hours aren't.

The True Work Life Calculator compares your current role against a job offer in **hours of life vs. hours of work**, not just dollars. You get roughly 5,840 waking hours a year. Every job buys some share of them. This tool shows how much, what it pays for them, and what the trade really costs — in the terms that matter to you.

## The idea

An hour isn't worth the same to everyone. So before any numbers, the calculator asks: **what does free time mean to you?** Family evenings, health and sleep, building your own thing, rest — name it, and every verdict speaks in those terms instead of just dollars. It also asks what you'd pay to buy back one hour, then holds the offer to your own price.

Then it answers, for both roles side by side:

- **Hours of life vs. hours of work** — your whole waking year split three ways: work + commute (what you sell), life upkeep (meals, chores, admin — awake, but not really yours), and the hours that are actually yours. As percentages, hours per year, and hours per day.
- **Effective hourly rate** — total yearly comp ÷ total yearly hours, work plus commute.
- **The deltas** — total comp difference, hourly rate difference, extra hours per year, and what those extra hours actually pay per hour (the marginal rate).
- **What it would take** — the base salary that would tie your current rate at the offer's schedule (bonus scales with base, so it's solved properly), and what the offer would be worth at your current schedule.
- **A verdict in life terms** — e.g. "You'd sell 43% of your waking year instead of 34%, giving up 515 hours a year of family evenings — 19% of the time that's actually yours."
- **Scenario check** — common shapes of offer priced against your current role: +10% / +25% total comp at longer hours, same pay at fewer hours, and the break-even base at the offer's schedule. Scenarios respect your entered weeks off and commute.
- **Copy summary** — a plain-text summary of the comparison for your notes or a negotiation.

Sample numbers are filled in so you can see how it works immediately. Replace them with your own.

## How the math works

- **Total comp** = base salary + bonus (entered as % of base) + equity/RSUs per year + other comp per year + sign-on bonus spread evenly over the years you'd stay.
- **Hours per year** = (hours per day × days per week + commute hours per week) × (52 − weeks off).
- **Effective hourly rate** = total comp ÷ hours per year.
- **Marginal rate** = extra total comp ÷ extra hours — what each additional hour the offer demands actually pays.
- **Break-even base** solves `base × (1 + bonus %) + equity + other + sign-on/year = current rate × offer hours`, so the bonus scales with the base being solved for.
- **Waking year** = (24 − sleep hours) × 365. **Actually yours** = waking year − life upkeep − work hours. Sleep and upkeep are adjustable inputs.
- Gross pay only: no taxes, benefits value, or equity risk. Equity counts at face value per year.

## Privacy

Nothing you type leaves your browser. The page is a single static HTML file with no backend, no analytics, no tracking, no storage, and no external requests of any kind — fonts are your system fonts, and inputs live only in memory while the page is open. Salary figures in URLs would leak through history and sharing, so there are none.

## Run it

It's one file. Open `index.html` in any browser, or serve the folder with any static host:

```sh
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Deploy (Cloudflare Pages)

1. Push this repo to GitHub.
2. In Cloudflare Pages, create a project and connect the repository.
3. Framework preset: **None**. Build command: *(leave empty)*. Output directory: **/** (repo root).
4. Deploy. Every push to the main branch redeploys automatically.

Any other static host (GitHub Pages, Netlify, Vercel, an S3 bucket) works the same way — there is no build step.

## License

MIT — see [LICENSE](LICENSE). Use it, fork it, make it yours.
