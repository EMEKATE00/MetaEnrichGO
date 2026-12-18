# MetaEnrich (MetaEnrichGO)

**Meta-analysis of functional enrichment across multiple gene lists, as a standalone R/Shiny app.**

[![DOI](https://img.shields.io/badge/DOI-10.34133%2Fcsbj.0157-blue)](https://doi.org/10.34133/csbj.0157)
![R](https://img.shields.io/badge/R-4.6-276DC3?logo=r)
![Bioconductor](https://img.shields.io/badge/Bioconductor-3.23-1a81c2)
[![License: MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE)

![MetaEnrich interface](www/images/metaenrichgo_overview.png)

MetaEnrich runs an over-representation analysis (ORA) on each of several gene lists and then combines the per-study p-values, so you can see which functional terms are consistently enriched across studies.

MetaEnrich is one of the two tools of the **[MetaOmixTools](https://github.com/EMEKATE00/MetaOmixTools)** suite (the other is [MetaRank](https://github.com/EMEKATE00/MetaRank)). This repository runs the MetaEnrich module on its own, for users who only need this tool. The module code in `modules/metaenrichgo/` is identical to the suite's. (The repository keeps its original name, MetaEnrichGO.)

- **Use it online (full suite):** <https://bioinfo.cipf.es/metaomixtools>
- **Paper:** Computational and Structural Biotechnology Journal, 2026 ([doi:10.34133/csbj.0157](https://doi.org/10.34133/csbj.0157))

## Features

- **ORA per list** with [`clusterProfiler`](https://bioconductor.org/packages/clusterProfiler/) against GO (BP/CC/MF), KEGG, Reactome or a custom annotation file
- **P-value combination** across studies with Fisher, Stouffer, Tippett or Wilkinson methods ([`metap`](https://cran.r-project.org/package=metap)), with a minimum number of datasets per term
- **Outputs:** results table, dot plot and bar plot, excluded-terms report
- **Organisms:** *Homo sapiens*, *Mus musculus*, *Rattus norvegicus*; **gene IDs:** SYMBOL, ENTREZID, ENSEMBL
- **Input:** file upload or pasted gene lists, with input validation and explanatory error messages
- **Reproducibility:** export/import of analysis parameters as JSON (with SHA-256 hashes of the input files) and a self-contained HTML report
- Example data, in-app user guide and FAQ

## Running locally

Works on Windows, macOS and Linux, from any folder you download it to.

**1. Requirements**

- [R](https://cran.r-project.org/) ≥ 4.6 (the published instance uses R 4.6 / Bioconductor 3.23)
- Optional: [RStudio](https://posit.co/download/rstudio-desktop/)
- Linux only: ImageMagick for the `magick` package, e.g. `sudo apt install libmagick++-dev`

**2. Download the repository**

```bash
git clone https://github.com/EMEKATE00/MetaEnrichGO.git
```

or click **Code → Download ZIP** on GitHub and unzip it anywhere.

**3. Install the R packages** (only missing ones are installed; the first time can take a while because of the Bioconductor annotation packages)

```bash
cd MetaEnrichGO
Rscript install_dependencies.R
```

**4. Start the app**

```bash
Rscript -e "shiny::runApp('.', launch.browser = TRUE)"
```

Or, in RStudio, open `app.R` and click **Run App**. From any other R session you can also run `shiny::runApp("path/to/MetaEnrichGO")`: Shiny switches to the app folder, so all relative paths (annotation tables, example data, help pages) resolve correctly.

Turn on **Use example data?** and press **Run** to try it with the four bundled example gene lists.

## Repository structure

```text
app.R                          # Standalone entry point (navbar, user guide, FAQ, contact)
install_dependencies.R         # Installs the missing R packages
modules/
├── shared/                    # Download menus, JSON parameters, HTML reports (shared with the suite)
└── metaenrichgo/
    ├── mod_metaenrichgo.R     # Shiny module (UI + server), identical to the suite
    ├── R/                     # ORA and p-value meta-analysis
    ├── example_data/          # Example gene lists
    ├── database_annotations/  # Copy of the annotation tables kept with the module
    └── www/                   # Module styles and example data bundle
database_annotations/          # Annotation tables read by the app (GO/KEGG/Reactome) + get_annotations.R
*.qmd, www/*.html              # Help pages (Quarto sources and rendered HTML)
www/standalone.css             # Page layout (same rules as the suite)
tests/                         # Manual test helpers
```

## Citation

> Grillo-Risco R, Kupchyk Tiurin M, Perpiñá-Clérigues C, Cordero Felipe FJ, Lozano Juárez S, Iglesia-Vayá M, García-García F. **MetaOmixTools: A User-Friendly Web Suite for Meta-analysis of Ranked Features and Functional Enrichment.** *Computational and Structural Biotechnology Journal*. 2026;35:0157. doi:[10.34133/csbj.0157](https://doi.org/10.34133/csbj.0157)

## Authors

Developed at the **Bioinformatics and Biostatistics Unit, Prince Felipe Research Center (CIPF)**, Valencia, Spain, as part of MetaOmixTools. Repository maintained by [Maksym Kupchyk Tiurin](https://github.com/EMEKATE00).

## License

[MIT](LICENSE)
