# Systems Decoded

An illustrated book and TV series that takes readers behind the scenes of how real-world systems are built, operated, and experienced.

## Repository structure

```text
SystemsDecoded/
├── _quarto.yml
├── styles.css
├── macros.tex
├── microbiome/
│   ├── _quarto.yml
│   ├── index.qmd
│   ├── ch1-lab.qmd
│   ├── resources.qmd
│   └── references.qmd
└── mutual-funds/
	├── _quarto.yml
	├── index.qmd
	├── ch1-mutual-funds.qmd
	└── references.qmd
```

## Volumes

- ** 1 — Microbiome Decoded**
  - From wet lab to web app*
- ** 2 — Mutual Funds Decoded**
  - *Mutual Funds: Behind the scenes*

## Rendering

Render each volume from its own folder:

```bash
cd /Users/anand/projects/AvilPage/SystemsDecoded/microbiome && quarto render
cd /Users/anand/projects/AvilPage/SystemsDecoded/mutual-funds && quarto render
```

The original `episode-*` folders remain in the repository as source notes during the transition to the volume-based publishing structure.

