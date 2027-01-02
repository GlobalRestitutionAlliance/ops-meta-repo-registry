# GRA Repository Registry

Source of truth for the GlobalRestitutionAlliance org: naming contract, repo inventory, legacy mapping, and track/domain classification.

> **PERMANENT STANDARD (2026-12-28):** Every repo registered here must conform to `CUBA_BASELINE_STANDARD.md` (workspace root) — canonical structure, Phases A–I pipeline, evidentiary doctrine (no fabrication; hash everything; status discipline), and the Research Thoroughness Doctrine (Kennedy–Lansky–Onassis exemplar). Binding on all sessions/agents/models. Amendment only by direct user directive.

> ## ⚠ DATA INTEGRITY ADVISORY (2026-12-31) — tribal-corpus fabrication contamination
> A marker scan found a fabricated "Wave 1" claim-content family — a non-existent "1986 ICJ Judgment Direct Reparations" mandate (the 1986 ICJ judgment is *Nicaragua v. United States*), malformed `$$40.00B` "Audited Pool" amounts, Nicaraguan port references (Corinto / Puerto Sandino / El Bluff), and "Republic of [Tribe]" jurisdictions — present in **4,365 live files across all 597 BIA tribal repos** registered under `hist:turtle-island`. The content is tracked and pushed in those PUBLIC repos. Per-repo histories show contested remediation (decontamination → revert → **revert-undo** → QA-fix → revert) with fabricated rows still present at HEAD.
> **Until a user/counsel-approved quarantine or purge completes: do not cite, rely on, or build upon `Master_*_Restitution_Crosswalk_*` files or comparable "Wave 1" claim rows in these repos.** The registry inventory itself (names, tracks, counts) is accurate; this advisory concerns repo CONTENT. Evidence & disposition options: workspace task ledger (local-only, not vendored).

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
- **Canada (amendment approved by user 2026-12-28):** `turtle-island-ca-<province>-<nation>` (e.g. `turtle-island-ca-bc-wetsuweten`, `turtle-island-ca-qc-kanienkehaka`, `turtle-island-ca-ab-sk-mb-prairies-metis`). Multi-province nations use the affected provinces (`sk-mb-cree`, `nl-qc-innu`, `on-qc-haudenosaunee`, `nu-nunavut-inuit`, `ab-sk-mb-prairies-metis`, `ns-nb-pe-mikmaq`, `on-mb-anishinaabe`, `yt-nt-gwichin` — finalized 2026-12-30 / 2027-01-02).
- **Pan-Americas Sovereign-Nation Unit Standard (North & South America — user directive 2027-01-02):**
  1. **1 Sovereign Nation/Tribe per Offending Country (`us`, `ca`, `ar`, `cl`, `es`, `gb`, `fr`, `dk`, `pt`, `va`, …):** NEVER split a continuous Indigenous nation or homeland across settler subnational borders (US states, Canadian provinces/territories, Argentine provinces, Chilean regions). Cross-border colonial division is Split ONLY by **offending nation-state** (matching `south-america-{ar,cl,es}-mapuche-master-litigation`, `turtle-island-{ca,dk,es,fr,gb,pt,us,va}-...-nunavut-inuit-master-litigation`, and `turtle-island-us-az-navajo-nation-arizona-new-mexico-utah-master-litigation`).
  2. **Live Slugs Preserved; Clean Future Rule:** Existing multi-province / HQ-state slugs stay permanent (zero URL churn). Newly added multi-province nations may either use `<nation>` without province prefixes (`turtle-island-ca-<nation>-master-litigation`) or list affected provinces as above, never creating separate per-province duplicate repos for the same nation.
  3. **Regional Parent Umbrella Hubs (`REGIONAL_COALITION_UMBRELLA`):** Regional/coalition repositories (such as the 7 Canadian Bill C-39 regional hubs `on-first-nations`, `bc-first-nations`, `ab-sk-first-nations`, `mb-first-nations`, `qc-first-nations`, `atlantic-first-nations`, `territories-indigenous`) coordinate multi-nation political organizations & corridor filings as `PARENT_HUB` umbrellas linking down to `INDIVIDUAL_NATION_SISTER_REPO` child repositories — they never replace sovereign nation repos.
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

### Registry remediation log (2026-12-30)

Turtle Island duplication audit + naming-contract remediation (user-directed):

- **10 tribal renames** — missing `<state>` slot repaired (GitHub-renamed; old URLs redirect; local folder remotes updated):

| Old name | New name |
|---|---|
| `turtle-island-us-native-village-of-akhiok-master-litigation` | `turtle-island-us-ak-native-village-of-akhiok-master-litigation` |
| `turtle-island-us-pribilof-islands-aleut-communities-of-st-master-litigation` | `turtle-island-us-ak-pribilof-islands-aleut-communities-of-st-master-litigation` |
| `turtle-island-us-paiute-indian-tribe-of-utah-indian-peaks-master-litigation` | `turtle-island-us-ut-paiute-indian-tribe-of-utah-indian-peaks-master-litigation` |
| `turtle-island-us-paiute-indian-tribe-of-utah-kanosh-band-master-litigation` | `turtle-island-us-ut-paiute-indian-tribe-of-utah-kanosh-band-master-litigation` |
| `turtle-island-us-paiute-indian-tribe-of-utah-koosharem-ba-master-litigation` | `turtle-island-us-ut-paiute-indian-tribe-of-utah-koosharem-ba-master-litigation` |
| `turtle-island-us-paiute-indian-tribe-of-utah-shivwits-ban-master-litigation` | `turtle-island-us-ut-paiute-indian-tribe-of-utah-shivwits-ban-master-litigation` |
| `turtle-island-us-washoe-tribe-of-nevada-california-dressl-master-litigation` | `turtle-island-us-nv-washoe-tribe-of-nevada-california-dressl-master-litigation` |
| `turtle-island-us-washoe-tribe-of-nevada-california-stewar-master-litigation` | `turtle-island-us-nv-washoe-tribe-of-nevada-california-stewar-master-litigation` |
| `turtle-island-us-washoe-tribe-of-nevada-california-washoe-master-litigation` | `turtle-island-us-nv-washoe-tribe-of-nevada-california-washoe-master-litigation` |
| `turtle-island-us-washoe-tribe-of-nevada-california-woodfo-master-litigation` | `turtle-island-us-nv-washoe-tribe-of-nevada-california-woodfo-master-litigation` |

- **3 dedup archives** — true duplicate clone pairs discovered (identical 15-commit histories incl. the 2026-11-24 corruption-revert); the state-slotted canonical twin is retained, the violating twin archived (reversible; not deleted). Archived twins uniquely contain `_fixed` repair variants (Dashboards/Matrix/complaints) — flagged for counsel review before any migration:
  - `turtle-island-us-washoe-tribe-of-nevada-california-carson-master-litigation` (canonical: `turtle-island-us-nv-washoe-tribe-of-nevada-california-carson-master-litigation`)
  - `turtle-island-us-te-moak-tribe-of-western-shoshone-indian-master-litigation` (canonical: `turtle-island-us-nv-te-moak-tribe-of-western-shoshone-indian-master-litigation`)
  - `turtle-island-us-paiute-indian-tribe-of-utah-cedar-band-o-master-litigation` (canonical: `turtle-island-us-ut-paiute-indian-tribe-of-utah-cedar-band-o-master-litigation`)
- **5 domain reclassifications** — `turtle-island-us-african-american-reparations-master-litigation` → `usrep`; `turtle-island-us-dw-nuclear-downwinders`, `turtle-island-us-er-extraordinary-rendition-victims`, `turtle-island-us-gt-guantanamo-detainees`, `turtle-island-us-ja-japanese-american-internees` → `north-america` (physically located in `US_DOMESTIC_VICTIMS/`; not Turtle Island victims). `hist:turtle-island` is now **647 = 594 active tribes + 3 archived duplicates + 50 state masters**.
- **14 local-only registrations** (flagged `local_only: true`, `pending_push: true`; flip flags + set GitHub timestamps on GRA push): 7 CA province/territory First Nations masters (`turtle-island-ca-ab-sk/atlantic/bc/mb/on/qc-first-nations`, `turtle-island-ca-territories-indigenous`) + 7 Nunavut Inuit per-offender sister repos (`turtle-island-dk/es/fr/gb/pt/us/va-nunavut-inuit`; sisters of `turtle-island-ca-nu-nunavut-inuit`). Built 2026-12-30 via the Bill C-39 retroactive vein & strata engine; 0 remotes; `PHASE_D_E_LOCAL_ONLY`.
- **Stale cross-reference repair** — in-repo references to the three pre-finalization CA names (`ca-prairies-metis`, `ca-nunavut-inuit`, `ca-haudenosaunee`; renames already carried via `previous_name`) fixed 2026-12-30: **141 files / 322 lines committed across the 14 local-only repos** (session-wide edits totaled 441 files / 829 lines; edits to frozen archive snapshots under `99_Archives_and_Manifests/` were reverted pre-commit per evidentiary doctrine, and untracked working-dir edits were left uncommitted by design); 5 historical creation-log lines preserved; one `.cypher` header residual found by adversarial audit and repaired (`turtle-island-ca-nu-nunavut-inuit` @ `0590e4a`); 10 DOCX twins flagged for counsel (binaries not auto-edited; per-path ledger in workspace task ledger). Local folder remotes for the 3 renamed CA repos + 10 renamed tribal repos updated to current names. Naming-reading note: per-offender sister repos for non-CA offending nations carry no province/state slot — `turtle-island-<offending-nation ISO2>-<victim>-master-litigation` (e.g., `turtle-island-va-nunavut-inuit` = Holy See vs Inuit Nunangat); the 2-letter offending-nation slot mechanically disambiguates from the `turtle-island-us-<state>-<tribe>` tribal pattern.

### Canadian hierarchy & Pan-Americas rollout log (2027-01-02)
- **7 CA regional umbrella parent hubs pushed live** (`local_only` / `pending_push` flags cleared; tagged `REGIONAL_COALITION_UMBRELLA` / `PARENT_HUB`): `turtle-island-ca-{ab-sk,atlantic,bc,mb,on,qc}-first-nations-master-litigation` + `turtle-island-ca-territories-indigenous-master-litigation`.
- **6 new CA individual-nation child repos created, pushed live & registered** (`INDIVIDUAL_NATION_SISTER_REPO` under the 7 regional parent hubs, enforcing the Pan-Americas 1-Nation-Per-Offending-Country rule): `turtle-island-ca-ns-nb-pe-mikmaq-master-litigation`, `turtle-island-ca-nb-wolastoqey-master-litigation`, `turtle-island-ca-on-mb-anishinaabe-master-litigation`, `turtle-island-ca-ab-blackfoot-master-litigation`, `turtle-island-ca-nt-tlicho-master-litigation`, `turtle-island-ca-yt-nt-gwichin-master-litigation` (bringing total live Canadian GRA repos to **20 = 7 regional parent hubs + 13 individual-nation sister repos**).

### Turtle Island 1-Code US↔CA Homogenization Log (2027-01-02)
- **Exact Naming Parity:** Subnational hubs = `turtle-island-<iso2>-<code2>-master-litigation` (**50 US states + 13 CA provinces/territories**); Sovereign Nations = `turtle-island-<iso2>-<1_primary_code2>-<nation>-master-litigation` (**1 unified repo per sovereign Nation per offending country**).
- **14 public CA repos renamed** (GitHub 301 redirects preserved): 7 stacked-province nation slugs collapsed to 1 primary seat code (`ns-mikmaq`, `on-anishinaabe`, `on-haudenosaunee`, `nl-innu`, `sk-cree`, `mb-prairies-metis`, `nt-gwichin`) + 7 regional umbrella hubs mapped to 1-code province/territory masters (`on`, `bc`, `mb`, `qc`, `ab`, `ns`, `nt`).
- **6 missing CA province/territory master hubs created & pushed live** (`sk`, `nb`, `nl`, `pe`, `yt`, `nu`) — bringing total live public Canadian GRA repos to **26 = 13 province/territory hubs + 13 sovereign nation repos**.
- **5 empty (`size=0`) `PRIVATE` shells archived non-destructively** (retained `PRIVATE`, `0` deletions): `nl-nunatsiavut-inuit`, `nwt-inuvialuit`, `qc-nunavik-inuit`, `archived-empty-20261230-ca-ns-mikmaq-master-litigation`, `archived-empty-20261230-ca-on-anishinaabe-master-litigation`.

## Files
- `registry/repos.json` — full inventory (**927 entries** as of 2027-01-02: **920 live GitHub repos** + **7 local-only** Nunavut per-offender sisters pending push, flagged `local_only`/`pending_push`) with `track`, `domain_legacy`, `default_branch`, `archived`. This is the single source of truth (legacy name → track/domain mapping is inline)..

## Guardrails (project-wide)
- No fabricated citations/IDs/amounts/authenticated-evidence claims.
- No `VERIFIED` without local hashed source artifact + human/legal sign-off.
- Captures default to `PUBLIC_CAPTURE_UNAUTHENTICATED` / `PENDING_LEGAL_REVIEW`.
- **Auth discipline:** GRA repos pushed with `GlobalRestitutionAlliance` account; R03LV1S repos with `R03LV1S`. Never mix. Clear `GH_TOKEN`/`GITHUB_TOKEN` env overrides before `gh auth switch`.

## Branch standard
- New repos: default branch `main`.
- Legacy `master` repos: migrate via server-side branch-rename in batches (idempotent, dry-run first); patch CI refs in same batch.
