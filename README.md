# Personal Knowledge Base

[Browse the published notes](https://ttsering-tech.github.io/personal-knowledge-base/) · [Topic index](notes/index.md) · [Activity log](notes/log.md)

This vault turns links, clippings, and short observations into searchable Markdown notes. It connects topics across geospatial analysis, agriculture, programming, and AI. Start with **Latest Finds** for three recent entries from different topics, or browse **Topics** to follow links between pages.

The Markdown files are the source of truth. You can edit them in Obsidian or any text editor. MkDocs builds the public site, and GitHub Actions publishes it to GitHub Pages.

## Run locally

Use Git and Python 3.12 to match the deployment environment. The commands below use a macOS or Linux shell. If Python 3.12 is installed as `python3.12`, use that command in place of `python3`.

```sh
git clone https://github.com/ttsering-tech/personal-knowledge-base.git
cd personal-knowledge-base
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
mkdocs serve
```

Open [the local preview](http://127.0.0.1:8000/). Saved edits reload automatically. Press Ctrl+C to stop the server. In a new terminal, activate the environment again before running MkDocs.

On Windows, create the environment with `py -3.12 -m venv .venv` and activate it in PowerShell with `.\.venv\Scripts\Activate.ps1`.

## Where things live

| Path | Purpose |
| --- | --- |
| [notes/](notes/) | Public Markdown pages, including the homepage and activity log |
| [AGENTS.md](AGENTS.md) | Instructions for organizing notes and keeping the website current |
| [mkdocs.yml](mkdocs.yml) | Site address, navigation, theme, search, and Markdown extensions |
| [hooks.py](hooks.py) | Counts top-level bullet entries for each topic in the navigation |
| [requirements.txt](requirements.txt) | Pinned Python dependencies |
| [deploy.yml](.github/workflows/deploy.yml) | GitHub Actions build and deployment |
| `raw/` and `processed/` | Local inbox and archived originals, excluded from Git |
| `site/` | Generated HTML and assets, recreated by MkDocs |

## Add notes

For a fresh clone, create the local inbox and archive once. These commands preserve any existing inbox contents.

```sh
mkdir -p raw processed
touch raw/New_Notes.md
```

1. Paste links or short notes into `raw/New_Notes.md`. Leave a blank line between entries. Save longer clippings as separate files in `raw/`.
2. Ask Codex to **ingest new notes** using [AGENTS.md](AGENTS.md), or follow those instructions manually. Ingestion is a separate step from building the site.
3. Put new entries at the top of the most relevant topic page. Use a short description, three to six keywords, and links such as `[[Remote_Sensing]]` for related topics.
4. For a new topic, use a filename such as `Remote_Sensing.md`, add a description to the index, and register it in the navigation in `mkdocs.yml`.
5. Refresh **Latest Finds**, append a brief entry to the activity log, archive the originals in `processed/`, and leave an empty inbox for the next batch.

**Privacy:** Everything under `notes/` can be published, including the activity log. Excluding the log from search does not hide it. Review titles, filenames, URLs, and summaries for sensitive information. Keep personal source files outside `notes/`. The inbox, archive, and Obsidian settings are ignored by Git, so back them up separately.

## Dependencies

Install the versions pinned in [requirements.txt](requirements.txt) together. MkDocs generates the site, Material for MkDocs provides the theme, and PyMdown Extensions adds Markdown features such as highlighted code blocks. The roamlinks plugin resolves wiki links, and exclude-search keeps the activity log out of search results. Obsidian and Codex are optional for local builds.

## Validate and publish

Run a strict build before pushing. Review the staged diff carefully because the repository and website are public. This example updates the SQL topic.

```sh
mkdocs build --strict
git status --short
git add notes/SQL.md notes/index.md notes/log.md mkdocs.yml
git diff --cached
git commit -m "Update SQL notes and recent finds"
git push origin main
```

Adjust the file list to include only the intended changes. A push to `main` triggers the [deployment workflow](https://github.com/ttsering-tech/personal-knowledge-base/actions/workflows/deploy.yml). It builds the site, uploads `site/` as an artifact, and deploys it to GitHub Pages. Check the workflow result and open the changed page to verify publication.

For a fork, update `site_name`, `site_url`, `repo_url`, and `repo_name` in `mkdocs.yml`. In **Settings → Pages**, select **GitHub Actions** as the publishing source.

### Troubleshooting

- **Missing plugin** — Activate the virtual environment and reinstall the pinned requirements.
- **Missing page or broken link** — Check the filename, capitalization, and underscores against the navigation and wiki links. Use `git status` to check for unintended deletions.
- **Changes missing online** — Confirm the commit reached `main`, then inspect the build and deploy jobs in Actions.

Based on the [Spatial Thoughts personal notes website template](https://github.com/spatialthoughts/personal-notes-website-template).
