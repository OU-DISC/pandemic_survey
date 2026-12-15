# Pandemic Visualization Literature

Interactive literature browser for visualization and visual analytics (VIS) research related to the COVID-19 pandemic. It accompanies a survey of how domain experts visualized pandemic data, and it lets readers filter the reviewed papers by the Survey I–III coding scheme.

**Browse the collection:** [pandemic-survey.disc.ourcloud.ou.edu](https://pandemic-survey.disc.ourcloud.ou.edu)

The browser is built with [SurVis](https://github.com/fabian-beck/survis). The bibliography, classifications, and site text in this repository are for the pandemic visualization survey maintained by [Aseel Basheer](https://github.com/AseelBasheer).

## What this collection covers

Papers were gathered around pandemic visualization and related themes: healthcare, epidemiological modeling, and emergency response. The set draws on the IEEE VIS Workshop on Visualization for Pandemic and Emergency Responses 2023 (Vis4PandEmRes) and a close reading of the literature.

The survey connects three questions:

- Which **data types** did authors visualize?
- Which **visual representations** did they use?
- Which **tasks** and **audiences** were those visualizations built for?

That reading is used to assess how ready current VIS practice is for a future pandemic, where it is thin, and what the community should improve.

The BibTeX collection is in [`bib/references.bib`](bib/references.bib) (about 390 entries). Open the in-browser **About** page for the abstract, the full coding scheme, and example figures (classification treemap, visual co-occurrence, data–chart heatmap, and related charts).

## How to explore the browser

- Filter with the keyword, author, journal, and conference/workshop clouds.
- Keyword tags are colored by coding category. Active filter chips use a separate set of colors.
- Combine selectors to narrow the list. Sparklines show how strongly other tags agree with the current filters.
- Use the timeline to see how the filtered set is spread across years.
- Open an entry for metadata, the abstract when one is available, a DOI or URL, and a PDF when one is included.

| Tag prefix | What it codes |
| --- | --- |
| *(none)* | Search themes such as `pandemic`, `healthcare`, `visualization` |
| `data:` | Input data type (tabular, time series, geospatial, network, text, imagery, and others) |
| `size:` | Data scale |
| `visual:` | Chart or view type (map, dashboard, line, bar, heatmap, network, and others) |
| `user:` | Intended audience |
| `interaction:` | Interaction level, from static to advanced or immersive |
| `tool:` | Toolkit, web app, desktop software, mobile, or immersive app |
| `level:` | Visualization level (disseminative, observational, analytical, model-developmental) |
| `task:` | High-level task (visualize, analyze, model, understand) |
| `advanced_algorithms:` | Whether advanced algorithms support analysis |
| `engagement:` | Whether the work is aimed at public dissemination |

## Run it locally

Open [`src/index.html`](src/index.html) in a browser. The page title and footer text live in [`src/properties.js`](src/properties.js). The About page is [`src/about.html`](src/about.html).

After you edit [`bib/references.bib`](bib/references.bib), regenerate the files the browser reads:

```bash
python update_data.py
```

The script watches the BibTeX file and rewrites `src/data/generated/`. Do not edit that generated folder by hand. Reload the browser to see the update. Stop the script when you are done.

Optional local assets, named with the BibTeX id:

- `src/data/papers_pdf/` — PDF of the paper
- `src/data/papers_img/` — PNG thumbnail

An Electron desktop wrapper is documented in [`electron/readme.md`](electron/readme.md).

## Built with SurVis

SurVis is a literature browser for survey articles, theses, and books. If you refer to the browser software, cite:

Beck, Fabian; Koch, Sebastian; Weiskopf, Daniel. Visual Analysis and Dissemination of Scientific Literature Collections with SurVis. *IEEE Transactions on Visualization and Computer Graphics*, 2016. [doi:10.1109/TVCG.2015.2467757](https://doi.org/10.1109/TVCG.2015.2467757)

The SurVis software in this repository is under the MIT license (Copyright 2015 Fabian Beck). See [LICENSE](LICENSE).
