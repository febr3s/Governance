# MOREL Repository Consolidation Log

## Context & Goal

Before proceeding to **Prioridad 1.1 ("Preparar el repositorio")** in [README.md](README.md) (auditing the main repo, adding the 4 essential community files, discussion channels, templates, `CITATION.cff`, etc.), all MOREL-related repositories are being consolidated and organized inside the **`morelrep`** GitHub organization.

---

## 2026-12-18 — Organization Audit & Topic Taxonomy Verification

### Completed
- Adopted a **3-layer GitHub Repository Topic taxonomy** (instead of renaming repos):
  1. **Role (1 per repo):** `core`, `collection`, `module`, `script`, `fork`, `meta`
  2. **Lifecycle Stage (1 per repo):** `production`, `development`, `pilot`, `planning`, `legacy`
  3. **Domain / Ecosystem (2–5 per repo):** `cultural-heritage`, `digital-heritage`, `digital-archive`, `digital-humanities`, `glam`, `collections`, `metadata`, `zotero`, `zotero-plugin`, `nodejs`, `open-source`, `governance`
- Applied topics across 17 repositories in `morelrep`.
- Verified live state with `gh repo list morelrep`: **18 repositories total** (14 active, 4 archived).

### Current Snapshot (`morelrep`)

**Active (14)**

| Repository | Visibility | Fork | Language | Topics |
| --- | --- | --- | --- | --- |
| `medios-resistencia` | PUBLIC | Yes (`morel-no-code-generator`) | HTML | *(untagged)* |
| `BibAV` | PUBLIC | Yes | HTML | `collection`, `collections`, `cultural-heritage`, `digital-humanities`, `production` |
| `dariah` | PUBLIC | Yes | HTML | `collection`, `cultural-heritage`, `digital-humanities`, `pilot` |
| `early-books` | PUBLIC | No | HTML | `collection`, `cultural-heritage`, `digital-humanities`, `pilot` |
| `queridogeneral` | PUBLIC | Yes | HTML | `collection`, `cultural-heritage`, `digital-humanities`, `pilot` |
| `morel-no-code-generator-dev` | PUBLIC | Yes | HTML | `core`, `cultural-heritage`, `digital-archive`, `digital-heritage`, `glam`, `production` |
| `morelcoop.github.io` | PUBLIC | No | HTML | `core`, `cultural-heritage`, `digital-archive`, `digital-heritage`, `glam`, `production` |
| `morelrep.github.io` | PUBLIC | No | HTML | `core`, `cultural-heritage`, `digital-archive`, `digital-heritage`, `glam`, `production` |
| `morel-local-generator` | PUBLIC | Yes | HTML | `core`, `cultural-heritage`, `digital-heritage`, `legacy` |
| `morel-no-code-generator` | PUBLIC | Yes | HTML | `core`, `cultural-heritage`, `digital-heritage`, `legacy` |
| `about` | PUBLIC | Yes | CSS | `cultural-heritage`, `fork`, `planning` |
| `zotero-viaf-reconciler` | PUBLIC | No | Python | `cultural-heritage`, `metadata`, `production`, `script` |
| `zotero-skin` | PUBLIC | No | — | `digital-humanities`, `module`, `nodejs`, `production`, `zotero`, `zotero-plugin` |
| `store-guides` | PRIVATE | No | — | `governance`, `meta`, `open-source`, `production` |

**Archived (4)**

| Repository | Visibility | Fork | Language | Topics |
| --- | --- | --- | --- | --- |
| `morel-theme-generator` | PUBLIC | No | HTML | `content-management`, `digital-humanities`, `metadata`, `zotero`, `core`, `cultural-heritage`, `digital-heritage`, `legacy` |
| `morel-theme` | PUBLIC | No | HTML | `core`, `cultural-heritage`, `digital-heritage`, `legacy` |
| `morel-theme-generator-test` | PUBLIC | Yes | HTML | `core`, `cultural-heritage`, `digital-heritage`, `legacy` |
| `content-creator` | PUBLIC | No | Python | `cultural-heritage`, `digital-heritage`, `legacy`, `module` |

### Findings / Open Items
- **`BibAVe` not found:** Listed in `repos.txt` / handoff, but `morelrep/BibAVe` could not be resolved via GitHub API (organization currently has **18** repos, not 19).
- **1 untagged repo remains in `morelrep`:** `medios-resistencia` (course readings & interventions for *"Medios desde la resistencia"*, semester 1-2026; forked from `morelrep/morel-no-code-generator`).
- **2 active `legacy` repos remain unarchived:** `morel-local-generator` and `morel-no-code-generator`.
- **Extra topics on archived `morel-theme-generator`:** Still includes `content-management`, `digital-humanities`, `metadata`, and `zotero`.
- **Private / missing org repos:** `store-guides` is private; `morelrep/.github` does not exist yet.

---

## Next Steps

### 1. Transfer 13 Repositories from `febr3s` to `morelrep`

All 13 repositories currently exist under `febr3s` as **public, unarchived, and untagged**.

| Done | Repository | Language | Fork | Description | Transfer URL | Notes |
| :---: | --- | --- | :---: | --- | --- | --- |
| [ ] | `MOREL-layout` | HTML | No | MOREL layout | https://github.com/febr3s/MOREL-layout/transfer | |
| [ ] | `name_extractor` | Python | No | Python script to generate an index of places from a digitized book | https://github.com/febr3s/name_extractor/transfer | |
| [ ] | `primerosl_scraper` | HTML | No | A scraper to store records for the digital collection Primeros Libros de las Américas | https://github.com/febr3s/primerosl_scraper/transfer | |
| [ ] | `Bolivar_scraper` | Python | No | *(none)* | https://github.com/febr3s/Bolivar_scraper/transfer | |
| [ ] | `description-extractor` | Python | No | *(none)* | https://github.com/febr3s/description-extractor/transfer | |
| [ ] | `wa-gbAPI-gatekeeping` | Python | No | Working around Google Books API gatekeeping | https://github.com/febr3s/wa-gbAPI-gatekeeping/transfer | |
| [ ] | `zotero-uploader` | JavaScript | No | Script to upload attachments to Archive.org using Zotero | https://github.com/febr3s/zotero-uploader/transfer | |
| [ ] | `zotero-skin` | JavaScript | No | *(none)* | https://github.com/febr3s/zotero-skin/transfer | **Name collision:** `morelrep/zotero-skin` already exists (`lang=-`, already tagged). Compare and resolve before transferring. |
| [ ] | `wiki-retriever` | Python | No | *(none)* | https://github.com/febr3s/wiki-retriever/transfer | |
| [ ] | `github-automator` | JavaScript | No | *(none)* | https://github.com/febr3s/github-automator/transfer | |
| [ ] | `post_generator` | Python | No | *(none)* | https://github.com/febr3s/post_generator/transfer | |
| [ ] | `BibAV_backup` | — | No | Automatic backup for the group library behind bibav.org | https://github.com/febr3s/BibAV_backup/transfer | |
| [ ] | `LinkedArt` | XSLT | Yes | Transforming IMA objects, creators, and exhibitions data to the Linked Art data model. | https://github.com/febr3s/LinkedArt/transfer | |

### 2. Apply Topics & Clean Up Organization Inventory
- [ ] Decide on and apply topics for `medios-resistencia` (e.g., `collection,pilot,cultural-heritage,digital-humanities` or `legacy` if retiring post-semester).
- [ ] Confirm status of `BibAVe` (deleted, renamed, or moved elsewhere) and update [repos.txt](repos.txt) accordingly.
- [ ] After transfers finish, classify and tag all 13 transferred repositories using the 3-layer taxonomy (`role`, `lifecycle`, `domain`).
- [ ] Archive remaining active `legacy` repos (`morel-local-generator`, `morel-no-code-generator`) if ready.
- [ ] Optionally remove the 4 extra topics on archived `morel-theme-generator`.
- [ ] Optionally create `morelrep/.github/profile/README.md` with an overview table of the consolidated organization (deciding whether to omit private `store-guides`).

### 3. Proceed to Prioridad 1.1 ("Preparar el repositorio")
Once the organization is consolidated and tagged, move on to **Prioridad 1** in [README.md](README.md):
- [ ] `0.` Audit the main repository.
- [ ] `1.` Add the 4 essential community files (`LICENSE`, `README.md`, `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`).
- [ ] Continue with discussion channels, homepage redesign, issue/PR templates, `good first issue` / no-code tasks, citation metadata (`CITATION.cff`, `codemeta.json`, Zenodo), and discovery portals.

---

## Reference Command

Verify all repositories in `morelrep` split into Active vs. Archived and sorted by topics:

```bash
gh repo list morelrep --limit 100 --json name,isArchived,repositoryTopics --jq '
  def rows($archived):
    [ .[] | select(.isArchived == $archived) ]
    | sort_by([(.repositoryTopics // [])[].name], .name)[]
    | "\(.name)\t[\([(.repositoryTopics // [])[].name] | join(", "))]";
  "=== ACTIVE REPOSITORIES ===",
  rows(false),
  "",
  "=== ARCHIVED REPOSITORIES ===",
  rows(true)
' | column -t -s $'\t'
```
