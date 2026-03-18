## Contributing

Outcomes Over Optics (OOO) is a whitepaper project presenting a results-first
leadership philosophy. Contributions to the whitepaper content, build tooling,
and supporting materials are welcome.

## Prerequisites

The following tools are required to build the whitepaper PDF:

- **Bash** (4.0+)
- **curl** - used to fetch the DM Sans web font
- **pandoc** - converts Markdown to PDF
  - macOS: `brew install pandoc`
  - Ubuntu: `apt-get install -y pandoc`
- **weasyprint** - PDF engine used by pandoc (install via `pipx install weasyprint`)
- **pango** - native library required by weasyprint
  - macOS: `brew install pango`
  - Ubuntu: `apt-get install -y libpango-1.0-0 libpangoft2-1.0-0`

## Building

Run the build script from the repository root:

```
./build
```

This will:

1. Fetch the DM Sans font (cached in `whitepaper/fonts/`)
2. Concatenate all whitepaper sections into `compiled/whitepaper.md`
3. Generate `compiled/whitepaper.pdf` using pandoc and weasyprint

## Directory Structure

```
.
├── build                  # Build script
├── compiled/              # Generated output (not committed)
│   ├── whitepaper.md
│   └── whitepaper.pdf
└── whitepaper/
    ├── style.css          # PDF stylesheet
    ├── fonts/             # Cached web fonts (not committed)
    ├── header.md          # Title, abstract, and table of contents
    ├── 01-*.md            # Whitepaper sections
    ├── ...
    ├── 08-*.md
    └── footer.md          # TL;DR and credits
```

## Editing Content

Each whitepaper section lives in its own file under `whitepaper/`. Section
headings use pandoc anchor attributes (e.g. `{#anchor-id}`) to ensure the
table of contents links in `header.md` resolve correctly in the compiled PDF.

When adding or renaming a section:

1. Create or rename the file in `whitepaper/`
2. Add an explicit anchor attribute to the `h1` heading
3. Update the table of contents in `whitepaper/header.md`
4. Update the `SOURCES` array in the `build` script

## Support

**Questions, Suggestions, Issues/Bugs**

Please post any questions, suggestions, issues or bugs to the issue
tracker on GitHub.
