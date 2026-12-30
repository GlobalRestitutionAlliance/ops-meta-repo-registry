# GRA Repository Registry

Source of truth for the GlobalRestitutionAlliance org: naming contract, repo inventory, legacy mapping, and track/domain classification.

> **PERMANENT STANDARD (2026-12-28):** Every repo registered here must conform to `CUBA_BASELINE_STANDARD.md` (workspace root) — canonical structure, Phases A–I pipeline, evidentiary doctrine (no fabrication; hash everything; status discipline), and the Research Thoroughness Doctrine (Kennedy–Lansky–Onassis exemplar). Binding on all sessions/agents/models. Amendment only by direct user directive.

## Naming Contract (v2)

### Grammar
```
[<track>-]<continent>-<offending-nation>-<victim-location>[-<event>]-master-litigation
```

`master-litigation` is the **terminal token** of every litigation repo. The event segment is optional and belongs only to an independent single-event repo; a jurisdiction master repo carries no event.

| Slot | Values | Notes |
|---|---|---|
| **track** (optional) | `historical` / `current` | omitted by default; track is carried by registry metadata and the parent folder |
| **continent** | `africa`, `asia`, `europe`, `north-america`, `south-america`, `pacific`, `moana-<subregion>`, `turtle-island` | `pacific` = Pacific theater umbrella (default, incl. West Papua); `moana-<subregion>` = Polynesian theaters only (`polynesia`, `micronesia`); `melanesia` retired 2026-12-21 (colonial racial label) |
| **offending-nation** | 2-digit ISO2 of the oppressing nation: `US`, `ID`, `FR`, `ES`, `PT`, `GB`, `BE`, ... | the government/institution that committed the transgression |
| **victim-location** | `<tribe>`, `<region>`, `<STATE>-<city>`, or the victim polity's own `<ISO2>-<country/region>` | self-identified name of the victims' land; **never the occupying/offending state's ISO** (`west-papua`, not `id-west-papua`; `ps-gaza`, not `il-gaza`). **No settler-colonial exonyms (user directive 2026-12-28):** use the people's own name — Kanaky, Māʻohi Nui, Karukera, Madinina, Wa'omoni, Nagalim, Kawthoolei, Ambazonia, Imuhagh, Kalaallit Nunaat |
| **event** (optional) | kebab-case description | only for an independent single-event repo, e.g. `lead-azide-detonation` |

### Casing rule (REQUIRED)
**All repo names are lowercase kebab-case** (matching the 700+ existing repos: `africa-us-sn-senegal-master-litigation`, etc.). No uppercase, no underscores — hyphens only. A segment may contain multiple hyphenated tokens (e.g., victim-location `ia-middletown` = Iowa/Middletown); the registry is the authority for parsing segment boundaries.

### Examples
- **Jurisdiction master:** `africa-us-sn-senegal-master-litigation`
- **Turtle Island (own format):** `turtle-island-us-ak-agdaagux-tribe-of-king-cove-master-litigation`
- **Independent single event:** `north-america-us-ia-middletown-lead-azide-detonation-master-litigation`
- **West Papua:** `pacific-id-west-papua-master-litigation`
- **Reparations:** `african-american-nl-reparations-master-litigation`

### Turtle Island (own format, honors victims)
`turtle-island-<offending-nation ISO2>-<state/province>-<tribe/nation>-master-litigation`.
Reserved for Indigenous North America; it is not an umbrella for the Pacific.
- **United States:** `turtle-island-us-<state>-<tribe>` (legacy BIA format; e.g. `turtle-island-us-sd-lakota-nation`).
- **Canada (amendment approved by user 2026-12-28):** `turtle-island-ca-<province>-<nation>` (e.g. `turtle-island-ca-bc-wetsuweten`, `turtle-island-ca-qc-kanienkehaka`, `turtle-island-ca-ab-sk-mb-prairies-metis`). Multi-province nations use the affected provinces (`sk-mb-cree`, `nl-qc-innu`, `on-qc-haudenosaunee`, `nu-nunavut-inuit`, `ab-sk-mb-prairies-metis` — finalized 2026-12-30).
- **Naming doctrine (user directive 2026-12-28):** victim-location uses the people's OWN self-determined name, never settler-colonial exonyms (e.g. Kanaky not New Caledonia; Māʻohi Nui not French Polynesia; Karukera/Madinina/Wa'omoni (Kalinago) not Guadeloupe/Martinique/Barbuda; Nagalim, Kawthoolei, Ambazonia, Imuhagh, Kalaallit Nunaat).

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
Canonical: `africa`, `asia`, `europe`, `north-america`, `south-america`, `pacific`, `moana` (Polynesia only), `turtle-island`

- `pacific` = Pacific theater umbrella (default; self-identification used by West Papuan movements). `moana` is retained only for Polynesian theaters: slug form `moana-<subregion>` (`polynesia`, `micronesia`). `melanesia` retired 2026-12-21 (colonial racial label).
- `turtle-island` = Indigenous North America only (cultural/historical token), not an umbrella for the Pacific.
- `north-america` / `south-america` = standard continents (US/Canada → north-america; no special "colony" token).
- Legacy aliases, retained until renamed: `latam` (= Latin America; 34 repos). `pacific` is canonical again (2026-12-21); the 18 `pacific-us-*` repos are unchanged.
- Note: `US_TURTLE_ISLAND_NATIVES/PACIFIC` is the BIA Pacific region (California tribes), unrelated to the Pacific theater.

### Reserved and pending
- **Hawaii (Polynesia):** reserved as `moana-polynesia-us-hi-hawaii-master-litigation`; no local repo exists (an earlier `US_HK_HAWAIIAN_KINGDOM` folder was removed - `HK` is Hong Kong's ISO code, Hawaii is `US-HI`).
- **US Virgin Islands:** geographically Caribbean, currently misfiled under `PACIFIC`; pending move to `LATIN_AMERICA` as `latam-us-vi-us-virgin-islands-master-litigation`.

### Rename log (2026-12-20, finalized 2026-12-21)
Local `CURRENT_EVENTS/` folders and GitHub remotes renamed to the v2 contract. Final names (2026-12-21) use the `pacific` theater token and the self-identified victim location `west-papua` (occupier ISO removed; `melanesia` retired as a colonial racial label). Earlier v1 names remain in git history only (old URLs redirect).
**Homogeneity rule (2026-12-21):** a master repo carries no event segment - `master-litigation` is the terminal token and events live inside the repo, never in its title.

| Final repository |
|---|
| `pacific-us-west-papua-master-litigation` |
| `pacific-id-west-papua-master-litigation` |
| `pacific-be-west-papua-master-litigation` |
| `pacific-ch-west-papua-master-litigation` |
| `pacific-de-west-papua-master-litigation` |
| `pacific-fr-west-papua-master-litigation` |
| `pacific-gb-west-papua-master-litigation` |
| `pacific-il-west-papua-master-litigation` |
| `pacific-rs-west-papua-master-litigation` |
| `pacific-ru-west-papua-master-litigation` |
| `north-america-us-ia-middletown-lead-azide-detonation-master-litigation` |

## Files
- `registry/repos.json` — full inventory (899 repos as of 2026-12-30) with `track`, `domain_legacy`, `default_branch`, `archived`. This is the single source of truth (legacy name → track/domain mapping is inline).

## Guardrails (project-wide)
- No fabricated citations/IDs/amounts/authenticated-evidence claims.
- No `VERIFIED` without local hashed source artifact + human/legal sign-off.
- Captures default to `PUBLIC_CAPTURE_UNAUTHENTICATED` / `PENDING_LEGAL_REVIEW`.
- **Auth discipline:** GRA repos pushed with `GlobalRestitutionAlliance` account; R03LV1S repos with `R03LV1S`. Never mix. Clear `GH_TOKEN`/`GITHUB_TOKEN` env overrides before `gh auth switch`.

## Branch standard
- New repos: default branch `main`.
- Legacy `master` repos: migrate via server-side branch-rename in batches (idempotent, dry-run first); patch CI refs in same batch.
