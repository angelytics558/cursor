# GitHub Pages model card template

This repository contains a GitHub Pages Markdown model-card template inspired by the public Google DeepMind Gemini Omni Flash model card.

## Files

- `index.md` - GitHub Pages Markdown template populated with Gemini Omni Flash example content.
- `_config.yml` - minimal GitHub Pages configuration using a supported Jekyll theme.

## Usage

Enable GitHub Pages for this repository and point Pages at the branch that contains `index.md`. GitHub Pages will render the Markdown file as the site homepage using the theme configured in `_config.yml`.

You can also preview it locally with any Markdown viewer or with Jekyll if your environment has it installed:

```bash
bundle exec jekyll serve
```

To reuse the template for another model, replace the example copy in `index.md` while keeping the section structure:

1. Model Information
2. Model Data
3. Implementation and Sustainability
4. Distribution
5. Evaluation
6. Intended Usage and Limitations
7. Ethics and Content Safety
