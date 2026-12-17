# GRA Repository Registry

Source of truth for the GlobalRestitutionAlliance org: naming contract, repo inventory, legacy mapping, and track/domain classification.

## Naming Contract (v1)

### Grammar (new `Current` repos)
```
<track>-<continent>-<offending-nation>-<location>-<event>
```

| Slot | Values | Notes |
|---|---|---|
| **track** | `Historical` / `Current` | full words |
| **continent** | `africa`, `asia`, `europe`, `north-america`, `south-america`, `pacific`, `turtle-island` | `pacific` = Oceania / Pacific Islands |
| **offending-nation** | 2-digit ISO2 of the oppressing nation: `US`, `FR`, `ES`, `PT`, `GB`, `BE`, ... | the government/institution that committed the transgression |
| **location** | historical: entire nation; current domestic: `<STATE>_<city>`; current international: `<ISO2>_<city/region>` | state/city for domestic; country/city for international |
| **event** | kebab-case description | `Lead-Azide-Detonation` |

### Casing rule (REQUIRED)
**All repo names are lowercase kebab-case** (matching the 700+ existing repos: `africa-us-sn-senegal-master-litigation`, etc.). No uppercase, no underscores — hyphens only. A segment may contain multiple hyphenated tokens (e.g., location `ia-middletown` = Iowa/Middletown); the registry is the authority for parsing segment boundaries.

### Examples
- **Current US domestic:** `current-north-america-us-ia-middletown-lead-azide-detonation`
- **Current France (future):** `current-africa-fr-sn-dakar-thiaroye-...`
- **Historical:** legacy names kept as-is (see below).

### Historical repos (legacy)
Existing historical repos are **NOT renamed**. They keep their legacy names:
- `africa-us-<iso>-<country>-master-litigation`
- `asia-us-...`, `latam-us-...`, `pacific-us-...`, `turtle-island-us-...`
- `african-american-...-reparations-master-litigation`

The registry maps each legacy name to its `track` and `domain_legacy` for metadata/search. Removing the continent prefix is explicitly **out of scope** (critical change, not adopted).

### Tracks
| track | meaning |
|---|---|
| `hist` | historical record / litigation archive |
| `curr` | current event / active modern transgression |
| `ops` | org infra / meta / registry |

### Continents
`africa`, `asia`, `europe`, `north-america`, `south-america`, `pacific`, `turtle-island`

- `pacific` = Oceania / Pacific Islands (existing usage; all 18 `pacific-*` repos are Pacific Islands).
- `turtle-island` = Indigenous North America (cultural/historical token).
- `north-america` / `south-america` = standard continents (US/Canada → north-america; no special "colony" token).

## Files
- `registry/repos.json` — full inventory (767 repos) with `track`, `domain_legacy`, `default_branch`, `archived`. This is the single source of truth (legacy name → track/domain mapping is inline).

## Guardrails (project-wide)
- No fabricated citations/IDs/amounts/authenticated-evidence claims.
- No `VERIFIED` without local hashed source artifact + human/legal sign-off.
- Captures default to `PUBLIC_CAPTURE_UNAUTHENTICATED` / `PENDING_LEGAL_REVIEW`.
- **Auth discipline:** GRA repos pushed with `GlobalRestitutionAlliance` account; R03LV1S repos with `R03LV1S`. Never mix. Clear `GH_TOKEN`/`GITHUB_TOKEN` env overrides before `gh auth switch`.

## Branch standard
- New repos: default branch `main`.
- Legacy `master` repos: migrate via server-side branch-rename in batches (idempotent, dry-run first); patch CI refs in same batch.
