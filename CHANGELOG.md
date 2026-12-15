# Changelog

## 1.0.4

- Default to GPT-6 Luna for new installations and disable reasoning for that model. Existing model selections are preserved.
- Update the default prompt to keep memorable details in your own words and allow shorter recaps. Custom templates remain unchanged.

## 1.0.3

- Exclude frontmatter from API requests using Obsidian's parser, including unsaved frontmatter and YAML values containing `---`.
- Make settings searchable in Obsidian 1.13 and later, while retaining the older settings screen.
- Explain API billing, note transmission, and key storage in settings and documentation.
- Refresh compatible dependencies, strict TypeScript checks, Obsidian lint rules, and Node.js 22/24 CI from the official plugin template.
- Merge the official template's three outstanding commits through `07ceb81`, preserving upstream history.
- Add regression tests and a validated release workflow with build provenance and all three installable assets.
- Fix version bumping so every release appears in the compatibility history; restore the missing 1.0.2 entry.

Minimum Obsidian version remains 1.8.7. No model requests run during automated tests.
