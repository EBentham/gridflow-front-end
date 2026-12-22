# gridflow front-end

Static documentation site for the [gridflow](https://github.com/EBentham/gridflow) pipeline and gridflow-models. A portfolio aimed at data-science recruiters in energy trading. **Not a product:** no fake live indicators, no SaaS-style KPIs, no dashboard chrome.

**A push to `main` publishes the site.** `.github/workflows/ci.yml` runs the checks on every pull request and on `main`, then deploys `site/hifi` to GitHub Pages. Merging is the owner's step.

## Commands

```bash
uv run --extra build gridflow-build --check              # repeatable-build audit; CI fails on drift
uv run --extra build --extra distil pytest -x -q
uv run --extra build gridflow-build [--only vendor/dataset]
uv run gridflow-serve                                    # local preview, port 8765
```

`gridflow-distil`, `gridflow-sample` and `scripts/run_notebooks.py` read real gridflow data and only run on a machine that has it (set `GRIDFLOW_SILVER_PATH`, `GRIDFLOW_BRONZE_PATH`, `GRIDFLOW_REPO_PATH`). Their output is committed, so the build and CI need no data.

`gridflow-drift-check` calls live vendor APIs. Never run it without the owner's explicit yes.

## How a page is made

1. Dataset notes live in a separate vault. `vault/<vendor>/*.md` here is a **generated mirror** of them (`open-meteo` → `openmeteo`, `neso-data-portal` → `neso_data_portal`). Never hand-edit the mirror: fix the note in the vault and re-sync.
2. `gridflow-build` (`src/gridflow_front_end/build.py`, Jinja2) combines each note's `page:` front matter with the vendor manifest `site/hifi/data/<vendor>.json` and the committed artefacts, through `templates/dataset.html.j2` and `hub.html.j2`. Generated HTML is gitignored.
3. The page content model and its limits are in `page_fields.py`. `vault/elexon/fuelhh.md` is a worked example.

Stack: HTML, CSS and vanilla JS, no bundler, no transpilation. Charts are SVG made at build time. Design spec: `DESIGN.md`; tokens: `site/hifi/assets/tokens.css`.

## Rules

- **Which source wins:** live API → gridflow code → vault note → rendered page. Do not fix a page by editing the page.
- `gridflow-build --check` proves the build is repeatable. It does not prove the content is right.
- **Honesty:** real data only, shown with dataset, unit and window. No "live" framing, timestamps or status badges. No unverified causes. No references to local data, planning labels or internal codes on a page. No em dashes in page copy.
- No literal `---` inside a note's front matter; escape EIC codes with `\x2D`.
- Positive net imbalance volume means the system is short. ENTSO-E `published_at` is the fetch time.
- The models page stays high level. The site carries no licence line.
- The design is locked (`DESIGN.md`, 2026-09-26). The dataset page anatomy is locked (2026-09-27): hero with quick facts → prose and chart → bronze raw feed → silver sample rows with a column guide → gold call and demo notebook → related datasets.
- Every page has the viewport meta tag, a `<main>` landmark, `aria-current="page"` on the active nav item, distinct `aria-label`s on the two `<nav>`s, and `aria-hidden="true"` on decorative icons.
- HTML filenames are kebab-case, except Elexon dataset codes keep their underscores (`system_prices.html`).
- This repo is public. Nothing private goes in it.

## Not wanted

Looking like a SaaS product or dashboard; performance metrics or uptime badges; Node or Go site generators; hand-written dataset pages that bypass the build; author photos, testimonials or hire-me calls to action.

## Process

- Never commit unless asked. A branch and a pull request per change; conventional commits, one concern each.
- `.planning/` is history from an older workflow, not instructions. The page authoring brief and review rubric in `.planning/v5/` are still the reference for writing a dataset page.
- Decisions: `docs/adr/`. Glossary: `CONTEXT.md`.
