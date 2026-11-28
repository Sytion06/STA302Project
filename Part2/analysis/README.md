# Ames housing analysis

`analysis.Rmd` is the source for `analysis.pdf`. It asks whether the relationship
between living area and sale price differs across dwelling types after adjusting
for other housing characteristics. The report contains five main sections:
data, model development, diagnostics and model selection, final results,
and conclusions. LOOCV compares candidates before the final model is chosen,
alongside AIC, residual diagnostics and sensitivity checks. Its appendices give the full
coefficients and compare the analysis with the Part 1 plan.

The report has 26 tables and 22 figures. It explains the choice of log price,
categorical ratings and type-specific area curves, while retaining the remaining
residual problems, influential-sale sensitivity and prediction limitations.
The CV scores inform model selection; they are not an independent final test.

## Render

Open `analysis.Rmd` in RStudio and choose Knit to PDF, or run from this directory:

```r
rmarkdown::render("analysis.Rmd", output_format = "pdf_document")
# Optional HTML:
rmarkdown::render("analysis.Rmd", output_format = "html_document")
```

Requirements are R with rmarkdown, knitr and MASS, Pandoc, and XeLaTeX.
R Markdown resolves relative paths from the document directory. In this
repository, the report reads the original data and saved preliminary model from
`../../Part1/ames_proposal/`. A standalone copy can instead use an adjacent
`data/` directory containing the same inputs.

The PDF hides source code and shows the generated results. HTML also shows the
analytical code. Rendering generates plots in `analysis_files/` and numerical
results, model snapshots and session information in `worksheet_outputs/`.
These generated directories are not required as inputs and are not committed.

## Checks and maintenance

The document checks agreement between the original text and CSV data, reproduces
the Part 1 baseline, checks key model results, and compares the LOOCV shortcut
against explicit refits. These checks run when the document is rendered.
No separate verification script is required.

When changing the analysis, render the Rmd and update the accompanying PDF.
Keep table and figure references in reading order. CSV and model exports use
staged writes; alternate model filenames are recorded in the export manifest
if an existing snapshot is locked.

## Scope

AI-assisted analysis and revision for group review. The report is supporting
analysis for the project, not the poster, recording or team contribution record.
The source data and Part 1 files are unchanged.
