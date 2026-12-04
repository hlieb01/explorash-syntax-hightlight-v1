# Explorash Syntax Highlight Bundles

This repository hosts the public manifest and installable syntax-highlight bundles used by Explorash. The app fetches `index.yaml` from the `main` branch when the user opens **Syntax Highlight Store** or taps **Refetch Manifest**.

## Manifest format

`index.yaml` is YAML with a `version` number and a `bundles` list. Each bundle has a stable `id`, display `title`, short `description`, relative PNG `icon` path, and a `highlights` list. Each highlight entry contains `fileType` (a filename suffix, such as `toml` or `gradle.kts`) and a relative `file` path to its JSON rules.

```yaml
version: 1
bundles:
  - id: toml
    title: TOML
    description: TOML syntax rules
    icon: icons/toml.png
    highlights:
      - fileType: toml
        file: highlights/toml.json
```

## Highlight JSON format

Each JSON file applies to exactly one filename suffix. A bundle can contain several JSON files. Rules use a fixed token vocabulary; they do not execute code and do not contain arbitrary regular expressions.

```json
{
  "fileType": "toml",
  "rules": [
    {"token": "commentHash", "color": "#78909C"},
    {"token": "keyValue", "color": "#7B1FA2"}
  ]
}
```

Supported tokens are `commentHash`, `commentDoubleSlash`, `commentBlock`, `stringDouble`, `stringSingle`, `section`, `keyValue`, `keyword`, `number`, `boolean`, and `xmlTag`. Color values use `#RRGGBB` or `#AARRGGBB`. Keep all file paths relative and do not use `..` path segments.

## Bundles

The catalog contains 21 bundles and 27 per-file-type JSON rule files. In addition to TOML, YAML, Gradle Groovy, Gradle KTS, and Scala, it includes TypeScript (`.ts`, `.tsconfig`, `tsconfig.json`), JavaScript (`.js`), HTML, Java, Dart, INI, `.config`, Java properties, XAML, XSD, CSS, SCSS, Markdown (`.md`), Python (`.py`), Shell (`.sh`), C, C++, Go, Rust, and SQL. Related formats are grouped into bundles; each file type still has its own JSON rules file. PNG icons live in `icons/`; the individual JSON files live in `highlights/`.
