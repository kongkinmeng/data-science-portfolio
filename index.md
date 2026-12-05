# Kong Kin Meng — Data Science Portfolio

Hi, I'm **Kong Kin Meng**, a data science student at the **University of Macau**. This site
collects my data science work — from a course exercise in geospatial visualization to a full team
project on Macao's visitor economy — and, for each project, states the research question, the data
behind it, what I found, what the analysis cannot support, and where the code lives.

## Skills

- **Python for analysis** — pandas, numpy: panel construction, joins, resampling, validation checks
- **Statistics** — scipy: Pearson and partial correlation, bootstrap intervals, Spearman rank agreement
- **Visualization** — matplotlib, seaborn, plotly, Dash; chart design assessed for truthfulness, function, form and insight
- **Geospatial analysis** — GeoJSON boundaries, point-in-polygon stop assignment, choropleth and density maps
- **Reproducibility** — Jupyter pipelines, `requirements.txt`, gated build scripts and `--check` verification
- **Machine learning basics** — linear and ridge regression, scikit-learn

## Projects

### Is Macao's Transport Keeping Up With Its Visitors? Visitor Arrivals, Hotel Occupancy and Bus Ridership in Macao

**Status:** Analysis and report delivered (November 2026) · **Team project**, CISC7204 Class E Team 01

**Research question:** Do monthly visitor arrivals, hotel occupancy and bus ridership in Macao move
together, and does the bus supply actually match where and when visitors are? Two questions
operationalise this: **RQ1** (co-movement of the three series on a common monthly grain) and **RQ2**
(the intra-year seasonal shape, and whether 2026 follows it), tested as three hypotheses on the
36-month recovery window 2023-01 … 2025-12.

**Data and method:** official Macao statistics — MGTO visitor headcount by statistical district and
hour, DSEC arrivals and hotel occupancy, DSAT monthly and quarterly ridership, with open boundaries and
timetables — cleaned into a 45-month panel, a 24-district × 24-hour panel and a 586-stop supply layer.
Association is measured by Pearson and partial correlation; the spatial and hourly mismatch by shares,
ratios and a cross-district supply elasticity. Everything is committed: cleaning scripts, two pipeline
notebooks, the dashboard and a data dictionary.

![Figure 1: Monthly visitor arrivals, 2015 to 2026](images/team_arrivals_trend.png)
*Figure 1: Monthly visitor arrivals. 39.41 million in 2019, collapse in 2020-2022, back to 40.07 million
in 2025 (+1.7% over 2019), with 32.18 million in the first nine months of 2026. The pandemic years are
banded out of the estimation window rather than smoothed over.*

**Key findings:**

- **Arrivals and ridership co-move** — r = 0.759 monthly (n = 36, p = 8.2 × 10⁻⁸) and r = 0.917 quarterly.
- **Arrivals and hotel occupancy co-move more strongly** — r = 0.913 monthly, r = 0.970 quarterly.
- **But occupancy adds nothing once arrivals are controlled** — the raw correlation of 0.741 collapses to
  a partial r = 0.179 (p = 0.303): the apparent link is largely the demand scale speaking.
- **The supply is spatially misaligned** — Taipa & Cotai absorbs 56.1% of visitor headcount against only
  28.7% of scheduled departures (ratio 0.51, i.e. 203 departures per visitor), while the Peninsula has 42.2% of headcount
  against 66.4% of departures (ratio 1.57, 66 departures per visitor).
- **And temporally misaligned** — 20.2% of visitor headcount falls between 00:00 and 05:59, when only
  3.6% of weekday departures run.
- **Ridership intensity is falling** — bus trips per visitor drop from 9.96 (2023Q1) to 5.56 (2025Q3),
  a 41-44% decline while arrivals grow.
- **Seasonality is stable, the level is not** — the 2026 shape repeats 2023-2025 (Spearman rho = 0.80) but
  sits above the base in all nine months; demand also concentrates inside the city (top three districts
  62.4%, cross-district supply elasticity 0.348).

![Figure 2: Zone-level demand and supply shares](images/team_zone_mismatch.png)
*Figure 2: Three shares per zone — visitor demand, scheduled departures and bus stops, January-July 2026.
A bar at the same height in all three groups would mean the supply follows the demand; none of the three
zones does.*

![Figure 3: Hour-of-day demand against supply](images/team_hourly_profile.png)
*Figure 3: Hour-of-day visitor demand share against weekday and weekend departure shares. The night hours
carry a fifth of the visitors and almost none of the scheduled service.*

![Figure 4: District-level visitor load](images/team_district_choropleth.png)
*Figure 4: The 24 DSEC statistical districts — visitor load, its 2026 shift and its density. Cotai alone
holds 43.7% of the 2023-2025 base on a single district (44.0% of the 45-month total).*

**Limitation.** The three series come from different measurement systems — bus ridership counts residents
as well as visitors, the district × hour figure is a sample of visitor presence rather than a count of
arrivals, and occupancy is a simple hotel mean — so they are compared as shares, ratios and correlations,
never added together. The test window is also the post-pandemic recovery itself, so the correlations
describe co-movement during a recovery, not a steady-state relationship; the nine published months of
2026 are a snapshot, not a full year.

**My contribution (team project, declared openly):** I led the visitor-arrivals module, including the
same-day / overnight split, and I own the master dataset — I merged the monthly and quarterly panels,
ran the validation checks that must pass before any figure is redrawn, and wrote the three arrivals
visuals of the report (long-run series, seasonal shape against 2026, and the month-by-month 2026
comparison). The report credits the full team: SONG ZHUOXI (coordination, plan, source-market
composition), KONG KIN MENG, FONG HIO LAM (scribe), KUAN CHI KIT (quality review), FONG CHIN WAI
(reporting and quality review) and XIAN QILAN (liaison).

**Repository:** [CISC7204-ClassE-Team01-portfolio](https://github.com/kongkinmeng/CISC7204-ClassE-Team01-portfolio)
— data, `data_processed/` panels, scripts, notebooks, a self-contained dashboard, the redacted final report
and the data dictionary. Student IDs are replaced by `[Student ID removed]`; no photographs, videos or
photo-bearing slides are included.

---

### Global City Population Visualization

**Status:** Completed · CISC7204 course project (Activity 8.01)

**Research question:** How are the world's cities distributed geographically, and what does the
distribution of large cities (population > 100,000) reveal about regional urbanization patterns?

Using `geoplotlib`, this project maps ~3.17 million city records from the GeoNames world cities database
(bundled with the geoplotlib package). It renders dot-density maps of all cities, aggregates city counts
by country, builds a Voronoi diagram for cities with a population above 100,000, and applies a Delaunay
triangulation to the large cities of Germany and Great Britain.

**Key findings:**
- The sample covers 234 countries with a mean of ~13,564 records per country — it is a sample, not a full census.
- Only 3,527 city records report a population above 100,000; these concentrate in Europe and Asia.
- Germany and Great Britain form dense Delaunay networks of large cities, reflecting high urbanization.

![Figure 5: Global distribution of city records](images/cell5.png)
*Figure 5: Dot-density map of all ~3.17M city records in the dataset.*

![Figure 6: Voronoi diagram of large cities](images/cell11.png)
*Figure 6: Voronoi tessellation of cities with a recorded population above 100,000.*

**Repository:** [CISC7204-mc652817-2026GitHub → Tutorial08-Cities](https://github.com/kongkinmeng/CISC7204-mc652817-2026GitHub/tree/main/Tutorial08-Cities)

---

## Responsible Sharing

- No photographs of people, group photos, videos or photo-bearing slide decks appear on this site or in
  either project repository.
- Student IDs are replaced by `[Student ID removed]`; member names are kept only where a team's authorship
  has to be declared.
- Both projects use public official statistics (MGTO, DSEC, DSAT, data.gov.mo) and open data mirrors,
  redistributed for academic, non-commercial coursework with the publishers credited; no credentials,
  API keys or restricted datasets are exposed.

## Quality Checks and Feedback

**Practice 09 review (October 2026).** Before submission the whole portfolio was reviewed, not only the
visualizations:

- **Website and links** — the live Pages site and the project repository link were verified publicly
  accessible (HTTP 200).
- **Images** — `images/cell5.png` and `images/cell11.png` were verified reachable and rendering on the
  live site.
- **Classmate feedback** — Fong Chin Wai (MC653748) reviewed the site and asked for captions explaining
  what each figure shows; the captions were added and committed as `5feaeeb`.
- **Re-check** — the public Pages site was re-verified after the change.

**This update (November 2026).** The site previously showed a single course exercise, which is a weak
answer to "does this person finish an analysis". In response, the team project was added here as a full
case — research question, data and method, four figures with captions, findings, a limitation, my
declared contribution and the repository link.

- **Figures** — the four team-project figures are copies of `figures/fig1_general_trend.png`,
  `fig2_zone_mismatch.png`, `fig3_hourly_profile.png` and `fig14_district_choropleth.png` from the project
  repository, renamed in `images/` and captioned here. All four are generated charts and maps: no
  photographs of people are used.
- **Completeness rule** — every project block on this page carries the same seven parts: title,
  research question, visualization, findings, limitation, status and repository link.
- **Commit** — this rebuild is committed as `6bd21e7`; the previous version remains in the history (and `5feaeeb` before it).
- **Privacy check** — no student IDs, credentials or restricted data appear on the site; the project
  repository replaces IDs with `[Student ID removed]`.

---

*Built with GitHub Pages. Last updated: November 2026.*
