# Report compilation

The original report was prepared in 2021 using RMarkdown and the Tufte handout format.

Successful recompilation in December 2026 used:

- Pandoc 2.19.2
- RMarkdown 2.33
- Tufte 0.15.0
- knitr
- pdfLaTeX
- LaTeX packages `tufte-latex` and `hardwrap`

Pandoc 3.11 produced LaTeX compatibility errors with the Tufte template. Pandoc 2.19.2 was therefore installed separately without replacing the system-wide installation.

To render the report, select the compatible Pandoc installation using `rmarkdown::find_pandoc(dir = pandoc_dir, cache = FALSE)`, where `pandoc_dir` is the directory containing the Pandoc 2.19.2 executable.

From the report directory, run:

```r
rmarkdown::render("report.rmd", output_file = "report.pdf")
```

The original scientific analysis has been retained. Changes made during portfolio preparation concern author metadata, document dating and rendering compatibility.