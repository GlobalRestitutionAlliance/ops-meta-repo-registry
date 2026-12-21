# GRA Repository Registry

Source of truth for the GlobalRestitutionAlliance org: naming contract, repo inventory, legacy mapping, and track/domain classification.

## Naming Contract (v2)

### Grammar
```
[<track>-]<continent>-<offending-nation>-<victim-location>[-<event>]-master-litigation
```

`master-litigation` is the **terminal token** of every litigation repo. The event segment is optional and belongs only to an independent single-event repo; a jurisdiction master repo carries no event.

| Slot | Values | Notes |
|---|---|---|
| **track** (optional) | `historical` / `current` | omitted by default; track is carried by registry metadata and the parent folder |
| **continent** | `africa`, `asia`, `europe`, `north-america`, `south-america`, `moana-<subregion>`, `turtle-island` | `moana` = Pacific/Oceanic theater umbrella; subregions `polynesia`, `melanesia`, `micronesia` |
| **offending-nation** | 2-digit ISO2 of the oppressing nation: `US`, `ID`, `FR`, `ES`, `PT`, `GB`, `BE`, ... | the government/institution that committed the transgression |
| **victim-location** | `<STATE>-<city>`, `<ISO2>-<country/region>`, `<ISO2>-<province>`, `<tribe>` | nation-state, province, county, city, or tribe of the victims |
| **event** (optional) | kebab-case description | only for an independent single-event repo, e.g. `lead-azide-detonation` |

### Casing rule (REQUIRED)
**All repo names are lowercase kebab-case** (matching the 700+ existing repos: `africa-us-sn-senegal-master-litigation`, etc.). No uppercase, no underscores — hyphens only. A segment may contain multiple hyphenated tokens (e.g., victim-location `ia-middletown` = Iowa/Middletown); the registry is the authority for parsing segment boundaries.

### Examples
- **Jurisdiction master:** `africa-us-sn-senegal-master-litigation`
- **Turtle Island (own format):** `turtle-island-us-ak-agdaagux-tribe-of-king-cove-master-litigation`
- **Independent single event:** `north-america-us-ia-middletown-lead-azide-detonation-master-litigation`
- **Melanesia (West Papua):** `moana-melanesia-id-west-papua-master-litigation`
- **Reparations:** `african-american-nl-reparations-master-litigation`

### Turtle Island (own format, honors victims)
`turtle-island-us-<state>-<tribe>-master-litigation`. Reserved for Indigenous North America; it is not an umbrella for the Pacific.

### Historical repos (legacy)
Existing historical repos are **NOT renamed**. They keep their legacy names:
- `africa-us-<iso>-<country>-master-litigation`
- `asia-us-...`, `latam-us-...`, `pacific-us-...` (legacy alias of `moana-*`), `turtle-island-us-...`
- `african-american-...-reparations-master-litigation`

The registry maps each legacy name to its `track` and `domain_legacy` for metadata/search. Removing the continent prefix is explicitly **out of scope** (critical change, not adopted).

### Tracks
| track | meaning |
|---|---|
| `hist` | historical record / litigation archive |
| `curr` | current event / active modern transgression |
| `ops` | org infra / meta / registry |

### Continents
Canonical: `africa`, `asia`, `europe`, `north-america`, `south-america`, `moana`, `turtle-island`

- `moana` = Pacific/Oceanic theater umbrella (owner-selected self-determination token). Subregions: `polynesia`, `melanesia`, `micronesia`; slug form `moana-<subregion>`.
- `turtle-island` = Indigenous North America only (cultural/historical token), not an umbrella for the Pacific.
- `north-america` / `south-america` = standard continents (US/Canada → north-america; no special "colony" token).
- Legacy aliases, retained until renamed: `pacific` (= `moana`; 18 `pacific-us-*` repos), `latam` (= Latin America; 34 repos).
- Note: `US_TURTLE_ISLAND_NATIVES/PACIFIC` is the BIA Pacific region (California tribes), unrelated to the Oceanic theater.

### Reserved and pending
- **Hawaii (Polynesia):** reserved as `moana-polynesia-us-hi-hawaii-master-litigation`; no local repo exists (an earlier `US_HK_HAWAIIAN_KINGDOM` folder was removed - `HK` is Hong Kong's ISO code, Hawaii is `US-HI`).
- **US Virgin Islands:** geographically Caribbean, currently misfiled under `PACIFIC`; pending move to `LATIN_AMERICA` as `latam-us-vi-us-virgin-islands-master-litigation`.

### Rename log (2026-12-20)
Local `CURRENT_EVENTS/` folders renamed to the v2 contract. GitHub remotes renamed to the same v2 names on 2026-12-20 (verified; old URLs redirect).

| Old | New |
|---|---|
| `current-north-america-us-ia-middletown-lead-azide-detonation` | `north-america-us-ia-middletown-lead-azide-detonation-master-litigation` |
| `current-pacific-be-id-west-papua-m113-rockets` | `moana-melanesia-be-id-west-papua-m113-rockets-master-litigation` |
| `current-pacific-ch-id-west-papua-small-arms` | `moana-melanesia-ch-id-west-papua-small-arms-master-litigation` |
| `current-pacific-de-id-west-papua-leopard-tanks` | `moana-melanesia-de-id-west-papua-leopard-tanks-master-litigation` |
| `current-pacific-fr-id-west-papua-thales-arms-transfers` | `moana-melanesia-fr-id-west-papua-thales-arms-transfers-master-litigation` |
| `current-pacific-gb-id-west-papua-bp-tangguh-arms` | `moana-melanesia-gb-id-west-papua-bp-tangguh-arms-master-litigation` |
| `current-pacific-il-id-west-papua-surveillance-arms-supply` | `moana-melanesia-il-id-west-papua-surveillance-arms-supply-master-litigation` |
| `current-pacific-rs-id-west-papua-krusik-mortars` | `moana-melanesia-rs-id-west-papua-krusik-mortars-master-litigation` |
| `current-pacific-ru-id-west-papua-arms-exports-biak` | `moana-melanesia-ru-id-west-papua-arms-exports-biak-master-litigation` |
| `current-pacific-us-id-west-papua-december-2026-unrest` | `moana-melanesia-us-id-west-papua-december-2026-unrest-master-litigation` |
| `historical-oceania-id-west-papua-indonesian-occupation` | `moana-melanesia-id-west-papua-master-litigation` |

## Files
- `registry/repos.json` — full inventory (779 repos) with `track`, `domain_legacy`, `default_branch`, `archived`. This is the single source of truth (legacy name → track/domain mapping is inline).

## Guardrails (project-wide)
- No fabricated citations/IDs/amounts/authenticated-evidence claims.
- No `VERIFIED` without local hashed source artifact + human/legal sign-off.
- Captures default to `PUBLIC_CAPTURE_UNAUTHENTICATED` / `PENDING_LEGAL_REVIEW`.
- **Auth discipline:** GRA repos pushed with `GlobalRestitutionAlliance` account; R03LV1S repos with `R03LV1S`. Never mix. Clear `GH_TOKEN`/`GITHUB_TOKEN` env overrides before `gh auth switch`.

## Branch standard
- New repos: default branch `main`.
- Legacy `master` repos: migrate via server-side branch-rename in batches (idempotent, dry-run first); patch CI refs in same batch.
