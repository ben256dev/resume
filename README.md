# Benjamin Blodgett Resume

[![Benjamin Blodgett Resume](https://shthub.org/u/benjamin/2026_resume.png?raw)](https://shthub.org/u/benjamin/2026_resume.pdf?raw)

This repo utilizes a AI Agent workflows to generate a pdf file using LaTeX. We utilize a vendored copy of ["Jake's Resume"](https://www.overleaf.com/latex/templates/jakes-resume/syzfjbzwjncs), a LaTeX template for the AI Agent to reference. We also provide a ``hero.md`` file that contains key details for generation of the resume.

Building the pdf from the source ``.tex`` file can be done with the following command:

```bash
mkdir -p .pdflatex && pdflatex -output-directory=.pdflatex resume.tex && cp .pdflatex/resume.pdf .
```

You may want to watch the pdf file for changes and automatically open it when it is updated. You can do this in a separate terminal with the following command:

```bash
evince resume.pdf
```
