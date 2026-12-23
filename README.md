# PLCT AI Data Unifier

Clones course repositories and converts their lessons into a normalized
Markdown dataset: one folder per course, with a `structure.json` describing the
course outline.

Supported course formats:

- [PetljaDoc](https://github.com/Petlja/PetljaDoc): lessons listed in `_sources/index.yaml`
- [PLCT](https://github.com/Petlja/PLCT-CLI): lessons under `source/`

## Setup

Requires [uv](https://docs.astral.sh/uv/), Git and Python 3.12+.

```bash
uv sync
cp config-sample.yaml plct-ai-data-unifier-config.yaml
```

The config file (YAML or JSON) has a top-level `repos` list. Each item is an
object with the repository's `url`:

```yaml
repos:
  - url: https://github.com/Petlja/demo_kurs
  - url: https://github.com/Petlja/PLCT-intro
```

The CLI is installed as `aidu`, with `plct-ai-data-unifier` and
`data-preprocessing` as aliases.

## Commands

### `aidu bootstrap`

Runs `get-pandoc`, `git-sync` and `prepare-dataset` in that order.

| Option | Default | Description |
|---|---|---|
| `--config` | `plct-ai-data-unifier-config.yaml` | Config file (`.yaml`, `.yml` or `.json`) |
| `--base-dir` | `repos` | Directory the repositories are cloned into |
| `--output-dir` | `dataset` | Directory the dataset is written to |
| `--jobs` | number of CPUs | Worker threads for conversion; `1` runs serially |

```bash
uv run aidu bootstrap --config plct-ai-data-unifier-config.yaml --base-dir repos --output-dir dataset
```

### `aidu get-pandoc`

Installs Pandoc through `pypandoc` if it is missing, otherwise prints the
installed version.

```bash
uv run aidu get-pandoc
```

### `aidu git-sync`

Clones each repository in the config into `--base-dir`, or fetches and pulls it
if it is already there. A target folder that exists but is not a Git repository
is skipped.

| Option | Default | Description |
|---|---|---|
| `--config` | `plct-ai-data-unifier-config.yaml` | Config file (`.yaml`, `.yml` or `.json`) |
| `--base-dir` | `repos` | Directory the repositories are cloned into |

```bash
uv run aidu git-sync --config plct-ai-data-unifier-config.yaml --base-dir repos
```

### `aidu prepare-dataset`

For every Git repository in `--base-dir`: detects its format, collects its
lesson files, converts them to Markdown with Pandoc, and writes them together
with a `structure.json` to `--output-dir/<course>/`.

| Option | Default | Description |
|---|---|---|
| `--base-dir` | `repos` | Directory holding the cloned repositories |
| `--output-dir` | `dataset` | Directory the dataset is written to |
| `--jobs` | number of CPUs | Worker threads for conversion; `1` runs serially |

```bash
uv run aidu prepare-dataset --base-dir repos --output-dir dataset --jobs 4
```

## Output

```
dataset/
  <course>/
    structure.json     # course outline: segments, titles, content paths, source types
    ...                # converted lesson files (.md), source/ and _sources/ dropped from the path
```

The `structure.json` schema is defined by the `UdBook` model in
[metadata_model.py](plct_ai_data_unifier/metadata_model.py).
