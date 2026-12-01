# STAT 250 · Introductory Statistics I

[Open the live collection](https://wdai0.github.io/STAT250-26F-vis/).

A GitHub Pages collection of self-contained HTML visualizations for Introductory Statistics I, Fall 2026.
Each visualization opens through a searchable, topic-grouped collection and can be downloaded as a complete HTML file to use and edit offline.
The homepage is an animated Galton board in the **Tactile paper** style: warm ivory, graphite, and matte brass, with gentle peg recoil and a soft settling motion.
The collection also includes Cars, NBA, 95% rule, Bootstrap CI, Three distributions, and Sample size & p-values.
The separate **Create your own** guide contains the original exploration principles and a copyable prompt template.
The **Real-world p-values** guide has Business, Physics, Medicine, and Technology tabs with paper links, labeled exact excerpts, contextual interpretations, and a shared classroom threshold control.
The **Type I & Type II errors** visualization compares two fixed normal sampling distributions while a single cutoff controls false alarms, missed effects, and power.
Its Explore and Explanation tabs, significance-level presets, and exact reset work in the standalone download.
Controls and plots take priority; detailed methods are collapsed or placed in a separate view.
The **Flashcards** page contains 52 concept cards across the 13 Module 3–4 review topics, with always-visible visual companions and emphasized answer keywords.
Open it through **Browse visualizations** or directly at `#flashcards`.
It contains no practice-question section, question-bank attachment, or Questions tab.
Practice questions remain separate and are not part of the published collection.

The **Module 6 diagrams** gallery is available through **Browse visualizations** under **Review**, or directly at `#module6-diagrams`.
It offers previews, a fit-to-window viewer, and individual SVG and PNG downloads for the overview and Topics 1–5 workflows, including paired differences.
**View diagram** opens the standalone viewer in a new tab, initially fitting the whole diagram; **Fit width** and zoom buttons allow closer reading. Fitted views adapt when the window changes size.
The gallery adds no lesson text or assessment questions.
Its `diagrams` registry list selects the reviewed SVG exports and their `png_source` counterparts under `diagrams/excalidraw/module6/`. The build publishes both formats unchanged and embeds them in the standalone HTML for offline viewing and downloads; including the PNGs makes that HTML larger.
PNG downloads use the reviewed exports, without browser conversion. Rebuild after replacing a reviewed export to update the gallery.

## Data sources and adaptations

The supplied `data/cars20.csv` and `data/nba23.csv` are authoritative for the data exploration visualizations.
The build embeds all 110 car records and 332 NBA records directly into the downloadable HTML files.
Source values and category spellings are retained; only display labels trim surrounding whitespace.
The Cars data in the original HTML differed from the CSV, so it was replaced.
The original NBA HTML was truncated before its application code, so its controls and statistical displays were rebuilt around the complete CSV.
The NBA visualization exposes all 28 numeric columns, with team and position filters.
Unspecified units and definitions remain labelled as unverified rather than inferred from plausible values.

The four probability and inference visualizations retain their supplied calculations and seeded simulations.
The 95% rule plot expands its vertical scale for narrow normal curves so their peaks remain visible.
This changes only the display, not the density or probability calculations.
The original files in Downloads are not modified.

The Galton board draws an independent left/right outcome at each row for every ball.
Its dot stacks show individual landed balls, and the optional reference shows the expected binomial counts for the same number of landings and selected settings.
Changing either setting clears the previous run; Reset clears the run while retaining the settings.
Pause freezes balls in flight, and reduced-motion mode replaces autoplay and animated rain with immediate batches.
The standalone file requires no external assets or data.

## Content and design references

The **Flashcards** content follows the instructor-supplied October 27, 2026 Modules 3–4 review handoff.
The handoff itself is not redistributed.
The page uses illustrative populations, reproducible resampling, supplied simulation counts, and model-based intervals; it does not contain exam items or student data.
Its decision cards use the course's `p ≤ α` convention, and matched interval/test examples avoid endpoint equality.
The standalone download includes all flashcards, styles, and visual controls without external dependencies.

The **Normal-based inference** visualization compares simulation and normal approximations in two tabs: **Hypothesis testing** and **Confidence intervals**.
An always-visible introduction before the tabs describes one hypothetical survey about use of a streaming app's offline-download feature in the past 30 days.
It defines the paid-subscriber population, random sample of 100, observed 60/40 result, unknown population proportion, and the two inference questions.
This shared context stays unchanged across tabs and controls; the test slider explicitly explores hypothetical sample results, while the confidence interval uses the original reference sample.
Each tab starts with 1,000 dots and an optional retrieval prompt, then reveals a density-scaled histogram and normal curve without removing the dots.
The two-sided test simulates 100 independent Bernoulli(0.50) responses per study; moving the observed proportion changes both p-values while retaining the same null draws.
The interval tab resamples a fixed sample of 60 yes and 40 no responses, with replacement; changing confidence from 80% to 99% changes percentile and normal (Wald) endpoints while retaining the sample, estimated SE, and bootstrap draws.
The normal calculations use the null-based SE for testing and the plug-in SE for intervals; the test uses the observed cutoff without a continuity correction.
The displays retain finite-simulation and discrete-versus-continuous differences and identify tied bootstrap endpoints.
The percentile convention is linear interpolation between order statistics (type 7), and separate seeded streams make the null and bootstrap distributions reproducible.
The normal CDF and interval endpoints are checked against independent Python references, and bin areas are checked to sum to one.
Open it at `#normal-inference`; the generated standalone file works without external assets.

The **t distribution & degrees of freedom** visualization compares Student’s t with the standard normal using a shared density scale.
The **Compare tail areas** tab fixes the cutoff; **Compare critical values** fixes the chosen total tail probability, with right, left, and two-sided options.
Degrees of freedom range from 1 to 1,000, and the optional **Why t?** tab explains the one-sample reference distribution and its assumptions.
Extreme critical values expand the shared horizontal range explicitly; a central view keeps the numerical cutoffs and warns when they are off-screen.
Probabilities include the full tails and are calculated independently of the visible plot; numerical checks cover normal references, Cauchy identities, symmetry, and quantile inversion.
Open it at `#t-distribution`; its standalone download requires no external assets.

The **Tests & confidence intervals** visualization illustrates exact test inversion for a two-sided normal-mean test with known population SD 2, sample size 16, and fixed observed mean 5.
Its sampling-distribution plot and candidate-mean strip share the same 0–10 scale, plot width, and margins; their moving candidate markers align vertically, and the fixed interval center aligns with the observed mean.
The candidate null mean moves while the data and standard error remain fixed; both shaded tails represent its p-value.
A finite sweep reveals the analytically computed non-rejected interval, with pauses at its exact endpoints and the observed mean.
The strict `p < 0.05` rejection rule retains endpoints in the closed 95% interval; decisions use unrounded bounds to avoid numerical disagreement.
The sweep supports pause, resume, replay, immediate reveal, reduced motion, and suspension when hidden.
Open it at `#test-ci-duality`.

The **Sample size & power** visualization varies the number of independent observations from 25 to 400 in a one-sided normal-mean test with known population SD 2.
It fixes alpha at 5% and the true alternative mean at 0.5 above the null mean of zero, so increasing sample size increases power and reduces Type II error.
Both sampling distributions share fixed horizontal limits in the overview; an optional magnified detail uses matched, explicitly changing scales.
The Explanation tab includes a power-versus-sample-size plot and a secondary, expandable explanation of MDE as a different design question with fixed target power.
Open it at `#sample-size-mde`; its complete HTML download requires no external assets.

The **Type I & Type II errors** model uses independent normal observations with known standard deviation 2 and sample size 25.
It tests a mean of zero against a positive mean, with a specified alternative mean of 1 and standard error 0.4.
The error probabilities come from the normal CDF, independently checked against Python's `math.erfc`; no studies are simulated.
The displayed expected counts per 1,000 condition on each panel's population truth.
The source fixes both distributions and the horizontal range, uses one cutoff with linked 10%, 5%, and 1% alpha presets, and distinguishes long-run error rates from the probability a particular decision is wrong.
Open it at `#type-i-type-ii-errors`.

The **Real-world p-values** guide is adapted from the October 13, 2026 three-paper teaching handoff (`stat250-real-world-p-values-handoff.md`).
It retains the original publication links and locations, separates author excerpts from instructor wording, and does not reproduce full abstracts or long result sentences.
The fourth tab uses the Microsoft/Bing A/B experiment in Section 5.5 of [Dmitriev et al. (KDD 2017)](https://doi.org/10.1145/3097983.3098024), checked against the original paper on October 13, 2026.
It distinguishes the initial p-value of 0.029 from an independent rerun with no statistically significant change; the rerun's exact p-value is not reported.
The threshold control illustrates a hypothetical decision rule, including the indeterminate case when a reported upper bound cannot settle a stricter cutoff; it does not reconstruct the papers' testing protocols.
Open it at `#real-world-p-values`; external paper links need a network connection, while the guide and its controls work offline.

The **Create your own** guide contains practical guidance and an expandable prompt template with a Copy prompt button.
Its address is `#create-your-own`; the former `#overview` address also opens this guide.
The homepage deliberately uses animated statistical imagery for play and discovery.
Keep the other visualizations and guide plain: prioritize controls, statistical content, and downloads, without promotional headlines or unnecessary animation.

The guidance paraphrases the supplied *Prompt Template for Interactive Data Exploration* (`prompts_interactive_data_exploration.pdf`):

- Pages 1–2: explicit questions and variables, consistent comparison scales and bins, separate display settings from data selection, report counts and missingness, verify units, and explain boxplot conventions.
- Page 3: adapt and revise prompts, check AI output, ask follow-up questions, preserve the student's own reasoning, protect sensitive information, and state the optional nature of AI-assisted exploration.

The descriptive-exploration prompt does not set restrictions on future inference visualizations.
The supplied Fall 2026 STAT 250-007 syllabus, pages 1–2, informs the broader course scope: data collection and study design; one- and two-variable summaries; probability; sampling distributions and bootstrap methods; confidence intervals and hypothesis tests for means and proportions; correlation and regression.
These topics guide future integration rather than representing visualizations already available.
The reference PDFs are not redistributed with the site, and the source course repository is not modified.

## Build and preview

The build uses Python 3.10 or later with no third-party packages.
The Galton statistical regression checks also use Node.js to exercise the actual JavaScript model.

```sh
python3 -m unittest discover -s tests -v
python3 scripts/build.py
python3 -m http.server 8000 --directory dist
```

Open [the local preview](http://localhost:8000).
Rebuild after editing sources, configuration, or styling, then refresh the browser.
The build recreates `dist/`, so edit the sources rather than generated files.
Generated asset and visualization URLs include content versions so a refreshed page loads matching navigation, styles, catalog data, and updated standalone files.

## Project structure

| Path | Purpose |
| --- | --- |
| `index.html` | Shared hub layout |
| `assets/theme.css` | Shared colors, typography, controls, and visualization styles |
| `assets/site.css` | Hub-specific layout |
| `assets/site.js` | Search, grouped navigation, links, embedded views, and downloads |
| `site.json` | Course identity, authorship, and homepage visualization ID |
| `visualizations.json` | Ordered list of visualization metadata and source paths |
| `sources/` | Editable HTML visualization sources |
| `data/` | Authoritative CSV inputs for Cars and NBA |
| `scripts/build.py` | Validation and standalone HTML generation |
| `tests/test_build.py` | Build-contract tests using temporary fixtures |
| `tests/test_galton_math.py` | Independent checks of the Galton probability model and event accounting |
| `tests/test_galton_motion.py` | Motion continuity, narrow layouts, and landing alignment with counted dots |
| `dist/` | Generated site uploaded to GitHub Pages |

## Navigation

**Browse visualizations** opens a searchable panel grouped by `category`.
Search matches titles, topics, and short descriptions.
Selecting an item closes the panel and displays the visualization at its existing `#id` link; the browser Back and Forward buttons also work.
The desktop header contains **Home**, **Real-world p-values**, **Create your own**, and **Browse visualizations**. On narrower screens the first three links appear inside the browse drawer.
Flashcards and Normal-based inference are available through Browse; the selected visualization's title appears in its page rather than as another top-level navigation item.
The activity toolbar groups **Open on its own** and **Download** above the current visualization.
The browse panel starts closed. It docks beside the activity on wide screens and opens as a modal drawer on narrower screens. Both support keyboard navigation and Escape to close.
Homepage topic shortcuts use the same registry and groups, so no separate navigation list needs maintaining.
The highlighted Browse button counts entries with `kind: "visualization"`; guides appear in the searchable collection under **Guides**.
The `homepage` ID in `site.json` selects the initial visualization; `#home` is an alias.
The build rejects a homepage ID that is missing from the registry.
The Galton animation can run beside the desktop panel. It suspends while the activity is hidden or covered by the modal drawer and preserves its current run.
Loaded visualizations retain their current controls and simulations when switching between them.

## Add a visualization

For conceptual diagrams, see the [Excalidraw authoring workflow](diagrams/excalidraw/README.md).
It documents the official hosted MCP, a repeatable connection/drawing smoke check, and the full-editor workflow for embedded SVG formulas.
A local canvas setup remains an uninstalled backup.
Diagram inputs and test artifacts are not automatically included in the published collection.
Reviewed exports can be embedded in visualization HTML using the standalone file requirements below.

1. Place an HTML file in `sources/` with a unique, descriptive filename.
2. Add exactly one `<!-- SHARED_THEME -->` inside its `<head>` and one `<!-- AUTHORSHIP -->` inside its `<body>`.
3. Adapt its typography, controls, layout, and chart colors to the tokens and components in `assets/theme.css`.
4. Add an entry to `visualizations.json` with its topic in `category`; registry order controls the order of topics and items within each topic.
5. Run the tests and build, then check the embedded and downloaded versions in a browser.

An example registry entry:

```json
{
  "id": "sampling-distribution",
  "title": "Sampling distributions",
  "description": "Explore how sample means vary across repeated samples.",
  "source": "sources/sampling-distribution.html",
  "category": "Sampling",
  "kind": "visualization"
}
```

IDs use lowercase letters, digits, and single separating hyphens, beginning with a letter.
`home` and `overview` are reserved for the homepage and legacy guidance aliases.
Each ID and resolved source path must be unique.
An empty registry (`[]`) is valid when no `homepage` is configured.
Use `kind: "guide"` and category `Guides` for a standalone guide, or `kind: "preview"` for a design demonstration.

The build embeds the shared CSS, authorship, and any configured CSV into each generated HTML file.
The iframe and Download button use that same generated file, so the online and downloadable versions stay aligned.
The download contains the complete visualization source; it does not capture the current interactive settings or simulation results.

For CSV-backed visualizations, add a `dataset` object to the registry entry:

```json
"dataset": {
  "source": "data/nba23.csv",
  "text_columns": ["Player", "POS", "Team"]
}
```

In its source script, use `const DATA = /* EMBEDDED_DATA */ [];` exactly once.
The build replaces the marker and empty array with complete records.
Listed text columns retain their original strings; other columns must be finite numbers or missing values (blank, `NA`, `N/A`, or `null`).
Missing numeric values become `null`, never zero.
To refresh these visualizations, replace the CSV, keep its column names, rebuild, and check the counts and summaries.
The generated HTML needs no CSV alongside it and performs no data fetching.

## Standalone files and consistency

Keep visualization scripts, CSS, and required data inside the HTML file.
Use inline SVG or embedded data URLs for required images and avoid CDNs, remote fonts, external stylesheets, JavaScript imports, and fetched data.
Preserve required third-party notices when incorporating existing code or libraries.
Use `sources/interface-preview.html` as the layout and control reference.
It remains a source fixture and is not published as a collection tab.
Add visualization-specific styles only when the shared theme does not cover the need.
When chart colors are set in JavaScript, read the shared CSS custom properties so charts use the same palette.

Importing an existing file requires both a visual adaptation and a behavior check.
Do not alter calculations or statistical assumptions as an incidental part of restyling.
For each new visualization, inspect desktop and narrow layouts, visible keyboard focus, labels, keyboard controls, readable plots, direct visualization links, and the Download button.
Open the downloaded file through `file://` with network access disabled and exercise all its controls.
Check statistical results against known examples or the original implementation where applicable.
The build validates paths, metadata, and required markers; it does not prove that arbitrary visualization JavaScript works offline or that its statistics are correct.

## Authorship

The visible credit is “Ideas and instructional design: [wdai0](https://wdai0.github.io)” and “Implementation: ChatGPT-6 Astra”.
Update `authorship.ideas` and the optional HTTPS link `authorship.ideas_url` in `site.json`, then rebuild.
The hub reads the same configuration, and every downloaded file includes visible credit and an HTML source comment.
The existing repository `LICENSE` is also embedded unchanged in a separate HTML source comment in every download and copied to `dist/LICENSE`.
This retains the MIT copyright and permission notice independently of the display credit.

## GitHub Pages

The [Pages workflow](.github/workflows/pages.yml) tests and builds on pull requests and on pushes to `main`.
Only `main` can deploy; a manual workflow run on `main` is also supported.
In the repository's **Settings → Pages → Build and deployment**, select **GitHub Actions** as the publishing source.
The workflow uploads only `dist/` and deploys it to the `github-pages` environment after a successful build.
Generated files do not need to be committed.
The public site URL appears in the deployment job and the repository's Pages settings.
All published file links are relative so the hub works under a project-site path.

See GitHub's [custom Pages workflow documentation](https://docs.github.com/en/pages/getting-started-with-github-pages/using-custom-workflows-with-github-pages) for deployment settings.
