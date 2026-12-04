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

The starter catalog contains TOML, YAML, Gradle Groovy, Gradle KTS, and Scala. PNG icons live in `icons/`; the individual JSON files live in `highlights/`.
