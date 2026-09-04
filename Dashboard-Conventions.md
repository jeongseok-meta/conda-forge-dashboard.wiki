# Dashboard Conventions

Source-of-truth rules for keeping the wiki consistent as the feedstock list grows.

- [Home](Home)
- [Feedstock Inventory](Feedstock-Inventory)
- [Maintenance Notes](Maintenance-Notes)

## Page Roles

| Page | Owns | Avoid |
| --- | --- | --- |
| [Home](Home) | Summary, navigation, external links | Long feedstock tables or historical notes |
| [Feedstock Inventory](Feedstock-Inventory) | Current row-level status for every tracked feedstock | Long explanations, investigation logs |
| [Maintenance Notes](Maintenance-Notes) | Resumable active work, blockers, gates, and future cleanup triggers | Completion history or every upstream PR update |
| [Dashboard Conventions](Dashboard-Conventions) | Definitions and update rules | Per-feedstock status details |

## Inventory Groups

- **Feedstocks I Created** lists active feedstocks introduced through a merged staged-recipes contribution authored by `jeongseok-meta`. A feedstock remains in this group when additional maintainers are added later.
- **Feedstocks I Co-Maintain** lists other active feedstocks whose current recipe explicitly names `jeongseok-meta` as a maintainer. Repository access inherited only through another maintainer team does not qualify by itself.
- **Feedstocks I Contribute To** lists the remaining active feedstocks with a merged contribution or a substantive open pull request from `jeongseok-meta`.
- Archived feedstocks and repositories represented only by closed, unmerged pull requests are excluded from the current inventory.

## Attention States

| State | Meaning | Use When |
| --- | --- | --- |
| 🟢 | No platform-coverage action is needed. | All expected native artifacts are present, or the package is `noarch`. |
| 🟡 | One or more native targets are missing. | A platform is absent, intentionally skipped, blocked by dependencies, or awaiting validation. |

Attention describes actionability, not package type. Keep `noarch` visible in the Platforms column, but mark it green because no native-platform work is required. Use 🟡 even when a native gap is intentional. Every yellow cell should include a compact linked reason; explain durable intentional limits in [Maintenance Notes](Maintenance-Notes) instead of overloading the table row.

For `linux-ppc64le`, follow the maintainer-discretion guidance in [conda-forge.github.io#2510](https://github.com/conda-forge/conda-forge.github.io/issues/2510), especially the [suggested champion/maintenance model](https://github.com/conda-forge/conda-forge.github.io/issues/2510#issuecomment-2950747435). A yellow PPC gap on this dashboard records missing coverage; it does not imply that a maintainer must add it. When PPC requires unavailable dependencies, unsupported upstream code, or disproportionate maintenance without a concrete user/champion, label it as intentionally not pursued and link the specific blocker plus this policy discussion. Revisit only when the blocker closes or a maintainer commits to the ongoing platform work.

## Recipe States

| Token | Meaning |
| --- | --- |
| `v1` | Feedstock uses `recipe.yaml`. |
| `v0` | Feedstock still uses `meta.yaml`. |
| `v0->v1` | Migration PR is open. |
| `v0->v1 queued` | Migration is prepared but intentionally waiting behind another PR or unblocker. |

## Platform Tokens

| Token | Platform |
| --- | --- |
| `l64` | `linux-64` |
| `la64` | `linux-aarch64` |
| `ppc` | `linux-ppc64le` |
| `osx` | `osx-64` |
| `arm` | `osx-arm64` |
| `win` | `win-64` |
| `all` | All applicable native targets are present. |
| `noarch` | Platform-independent package. |

## Update Workflow

1. Verify current state from upstream feedstock PRs, Anaconda artifacts, and recipe files.
2. Update the smallest affected row in [Feedstock Inventory](Feedstock-Inventory).
3. Add or revise [Maintenance Notes](Maintenance-Notes) only for work that still needs attention: active PR evidence, blockers, time gates, ordered follow-ups, or release-triggered cleanup.
4. Keep row language compact; link evidence instead of copying long investigation text into the inventory.
5. Keep the public wiki limited to public evidence. Before publishing, scan for absolute local paths, private hostnames or URLs, non-public review/task identifiers, and private coordination details.
6. After editing, check heading structure, internal wiki links, and row counts before publishing.

## Scaling Rules

- Add new high-volume data to a dedicated page and link it from [Home](Home), rather than expanding `Home`.
- Prefer one canonical table per data category so counts and status terms do not drift.
- Keep definitions on this page; other pages should link here instead of repeating the full legend.
- Delete completed or stale notes once no action remains; Git and upstream links already preserve history.
