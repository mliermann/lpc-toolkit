# LPC Asset Toolkit: Implementation Plan

**Status:** Proposed architecture, pending requirements decisions  
**Target:** Python 3.12+, Arcade 3.x, Tiled-compatible exports  
**Scope:** Reusable asset pipeline, character sprites, procedural world and location maps, and Arcade runtime integration.

## 1. Requirements questions and provisional decisions

| Question | Provisional decision | Consequence if changed |
|---|---|---|
| Fully procedural worlds or authored templates? | Hybrid: procedural macro layout plus reusable location templates | Pure authored maps reduce generator scope |
| Overworld and detailed locations? | Hierarchical world graph with separate maps per location | Single seamless map requires streaming earlier |
| Full Universal LPC compatibility? | Start with a pinned subset; expand through adapters | Full catalogue on day one adds substantial metadata work |
| CLI/API or GUI? | Python API and CLI first; Tiled as visual editor | Custom GUI becomes a separate workstream |
| Download assets automatically? | Explicit local import and optional controlled acquisition | Automated scraping introduces reliability and rights concerns |
| Independent package? | Yes, independently versioned library and CLI | Game-specific implementation would simplify interfaces but reduce reuse |

**Additional decisions:** target platforms (desktop first proposed), acceptable generation latency, world size, game coordinate conventions, licence policy, and whether game-time procedural generation is required. Do not block initial work on these decisions.

## 2. Goals and boundaries

### Goals
1. Ingest and normalize diverse LPC tiles, objects, characters and animation layers.
2. Compose reproducible characters with validated layering, animation coverage and attribution.
3. Generate connected, playable overworlds and detailed location maps with configurable rules.
4. Export portable maps and spritesheets to standard formats and run them in Arcade.
5. Provide deterministic, testable, headless processing with clear errors and provenance.

### Non-goals for v1
- Full RPG gameplay framework, quests, combat or inventory.
- A replacement for the Tiled map editor.
- Guaranteeing every historical LPC asset works without an adapter.
- Unrestricted scraping or redistribution of third-party art.
- Multiplayer or server-side world simulation.

## 3. Architecture

```mermaid
flowchart LR
  A[Local LPC packs / approved sources] --> B[Import and inspect]
  B --> C[(Asset registry + provenance)]
  C --> D[Character composer]
  C --> E[Terrain and object catalog]
  E --> F[World planner]
  F --> G[Location generator]
  D --> H[Spritesheet exporter]
  G --> I[Map exporter]
  H --> J[Build manifest + credits]
  I --> J
  I --> K[TMX / TSX / Tiled JSON]
  H --> L[PNG / animation JSON]
  K --> M[Arcade adapter and sample game]
  L --> M
```

**Core principle:** asset data, procedural algorithms and export logic must not depend on Arcade or an active graphics context. Only the optional runtime adapter imports Arcade.

### Suggested package layout

```text
lpc-toolkit/
  pyproject.toml
  src/lpc_toolkit/
    assets/          # import, catalog, provenance, validation
    images/          # slicing, palette, alpha, packing
    characters/      # layer rules, animation specs, composition
    terrain/         # terrain tags, adjacency, Wang/autotile rules
    worlds/          # seeded world graph, biomes, roads, rivers
    locations/       # templates, buildings, dungeons, placement
    maps/            # typed intermediate map representation
    exporters/       # TMX, TSX, Tiled JSON, PNG, metadata
    arcade_adapter/  # loader helpers, animations, collisions
    cli/             # Typer commands
  tests/
    unit/
    property/
    golden/
    integration/
    fixtures/
  examples/
    character_build/
    village_world/
    arcade_demo/
  docs/
    schemas/
    recipes/
    compatibility/
```

## 4. Canonical data contracts

Use Pydantic for external configuration and validation; use frozen dataclasses or typed immutable models for hot-path internal structures. Version schemas from the beginning.

**AssetRecord**: stable logical ID, source URI, source version/commit, local path, SHA-256, dimensions, tile size, animation/layout spec, tags, author(s), licence(s), attribution text, derivative lineage, import warnings.

**TileDefinition**: tile ID, source image region, terrain tags, edge/corner compatibility, placement weight, passability, collision geometry, elevation, animation frames and duration, render layer.

**CharacterRecipe**: base body, head, hair, clothing/equipment layers, palette substitutions, animation set, directional variants, layer ordering and per-animation overrides.

**MapDocument**: schema version, tile dimensions, finite/infinite bounds, ordered tile layers, object layers, tileset references, collision/nav properties, portals, spawn points, generator seed and settings.

**WorldDocument**: seed, region graph, biome field, settlement locations, travel connections, links to individual MapDocuments and generation metadata.

**BuildManifest**: input hashes, generator version, configuration hash, outputs and checksums, dependency versions, provenance and aggregated attribution.

Never use a global Tiled GID as a persistent logical tile ID: map-specific firstgid offsets and flip flags must be resolved during export.

## 5. Asset ingestion and catalogue

1. Import explicit folders, ZIP archives or pinned repository checkouts. Validate archive paths and sizes before extraction.
2. Inspect PNG mode, dimensions, alpha, colour profiles, grid alignment and duplicate hashes.
3. Support adapter definitions for irregular sheets, margins, spacing, offsets, frame order and directional layouts.
4. Parse curated source metadata and Universal LPC `CREDITS.csv`; flag missing or ambiguous authorship/licences.
5. Preserve originals in a read-only source cache; generate normalized derivative images separately.
6. Provide searchable tags: biome, terrain, interior/exterior, object category, collision, animation, source, licence.
7. Produce an import report with accepted, quarantined and rejected assets, plus actionable diagnostics.

**Licence gate:** fail release builds on unknown licence, unresolved required attribution or incompatible distribution policy. Track all contributing layers in composite outputs. Do not assume all LPC assets have identical terms or that software and art licences are interchangeable. Obtain a project-specific legal review before redistribution.

## 6. Character and spritesheet composition

### Pipeline

```mermaid
flowchart TD
  A[Character recipe] --> B[Resolve asset IDs]
  B --> C[Validate compatible body / animation / direction]
  C --> D[Resolve per-frame layer ordering and offsets]
  D --> E[Apply palette transformations]
  E --> F[Alpha composite frames]
  F --> G[Pack frames into atlas]
  G --> H[PNG + animation metadata + credits]
```

**Important implementation details**
- Define animation descriptors explicitly rather than assuming one universal sheet layout. Include action, direction, frame count, frame size, frame duration, origin/pivot and source coordinates.
- Support animation-specific draw order (e.g. held weapon or arms moving in front of/behind torso).
- Require consistent canvas and alignment; allow transparent padding and per-layer offsets, but reject accidental resizing.
- Implement palette swaps through explicit source-to-target colour tables, preserving alpha and non-target pixels.
- Composite in RGBA with Pillow; use nearest-neighbour sampling only when resizing is explicitly requested.
- Emit either traditional grid sheets or packed atlases with JSON frame rectangles, pivots, duration and animation names.
- Detect missing animation frames and incompatible layers; allow a documented fallback policy only when explicitly configured.
- Cache by recipe + input checksums + tool version; support batch generation and incremental rebuilds.

**Acceptance fixture:** compose a walking character with body, hair, shirt, trousers and weapon in four directions; verify each frame, layering and credits against an approved golden reference.

## 7. World and location generation

### Hierarchical strategy

```mermaid
flowchart TD
  S[Seed + world config] --> W[Region / biome field]
  W --> H[Hydrology and terrain constraints]
  H --> P[Settlements / landmarks / road graph]
  P --> O[Overworld map + location links]
  P --> L[Location-specific templates and generators]
  L --> V[Village / forest / cave / interior]
  V --> T[Terrain autotiling and decorations]
  T --> C[Collision / spawn / portal validation]
  C --> X[Map export]
```

### Overworld generation
1. Produce seeded elevation, moisture and temperature fields (noise plus configurable masks); classify biome tiles.
2. Enforce river downhill flow, coast continuity and valid terrain transitions; use explicit constraint repair where necessary.
3. Place landmarks and settlements using spacing, biome and accessibility rules.
4. Connect required settlements via a weighted graph (minimum spanning backbone plus optional loops), then route roads with A* over terrain costs.
5. Generate world graph IDs and deterministic location seeds derived from the root seed and stable location IDs.
6. Support fixed-size regions first (e.g. 128 x 128 logical cells); add chunk streaming when measured needs justify it.

### Detailed locations
- Start with forest clearing, village, single-room interior and cave templates.
- Compose terrain, roads, buildings, vegetation and interactive objects through rule-based passes.
- Reserve footprints and entrances before placing decorative objects.
- Use object metadata for collision shapes, interaction triggers, render sorting, spawn and portal destinations.
- Apply tile adjacency/autotiling rules for terrain edges, paths, water and walls; provide manual overrides.
- Validate walkable connectivity from spawn to exits and required objectives using flood fill or A*.
- Preserve author-edited maps by distinguishing generated and locked regions, or regenerate from a source recipe rather than modifying exports blindly.

**Generation failure policy:** bounded retry count followed by an explicit error report including seed and failed constraint; never silently emit an unplayable required location.

## 8. Export formats and Arcade integration

| Output | Contents | Primary consumer |
|---|---|---|
| `.tmx` | Orthogonal map, ordered layers, tile GIDs, object groups and custom properties | Tiled editing/interchange |
| `.tsx` | External tileset definitions, tile properties, animations, collision where supported | Tiled |
| Tiled `.json` | Equivalent map with relative image paths and supported properties | Arcade 3.x |
| `.png` | Tileset textures, composed character sheets, atlas pages | Arcade textures |
| `.json` animation manifest | Named actions, directions, frame rectangles, timing, pivots | Arcade adapter |
| `.json` world manifest | Map links, portals, locations and seeds | Game world loader |
| `CREDITS.txt` / `.csv` | Deduplicated author and licence attribution for included outputs | Game distribution |

**Export rules:** relative paths; stable ordering; deterministic GID assignment; tile flip-bit handling; explicit layer ordering; integer pixel coordinates; tileset margins and spacing; separate collision and render metadata. Avoid embedding absolute local paths.

**Coordinate convention:** use top-left, Y-down grid coordinates internally for Tiled compatibility; convert to Arcade's world-space convention in one tested adapter. Define object anchor and sprite pivot semantics explicitly.

**Arcade smoke test:** load exported Tiled JSON with `arcade.load_tilemap`, create a scene from the map, render layers, move a character through walkable cells, collide with obstacles, and transition through a portal. TMX must also reopen in Tiled without broken tileset links. Do not assume all Tiled features are supported by Arcade; maintain a compatibility matrix and downgrade/diagnose unsupported features.

## 9. Public API and CLI design

### Python APIs (proposed)
- `AssetCatalog.import_path(path, adapter=...) -> ImportReport`
- `AssetCatalog.query(tags=..., licence_policy=...) -> list[AssetRecord]`
- `CharacterComposer.compose(recipe) -> ComposedCharacter`
- `WorldGenerator.generate(config, seed) -> WorldDocument`
- `LocationGenerator.generate(kind, context, seed) -> MapDocument`
- `MapValidator.validate(map_doc) -> ValidationReport`
- `ExportPipeline.build(project_config, output_dir) -> BuildManifest`

### CLI commands (proposed)
- `lpc assets import ./vendor/lpc --manifest assets.yaml`
- `lpc assets audit --strict`
- `lpc character build characters/hero.yaml --out build/characters/`
- `lpc world generate worlds/demo.yaml --seed 12345 --out build/world/`
- `lpc map validate build/world/village.json`
- `lpc export --format tiled-json,tmx --out build/`
- `lpc build --config lpc-project.yaml --strict`

Commands are interface specifications, not claims of existing functionality. Emit machine-readable diagnostics and nonzero exit codes on errors. Support `--dry-run`, `--json`, `--verbose`, and explicit configuration files where applicable.

## 10. Engineering quality and testing

**Tools:** pytest, pytest-cov, Hypothesis, Ruff, mypy, Pillow, Pydantic, Typer, NumPy where measured beneficial, defusedxml or a safe XML writer/parser, and GitHub Actions. Pin and lock tested dependency versions. Keep Arcade optional for headless build environments.

| Test layer | Required checks |
|---|---|
| Unit | image slicing, alpha blending, palette transforms, GID encoding, coordinate transforms, tile adjacency |
| Property | same seed/config produces same result; all IDs resolve; no out-of-bounds placements; reachable mandatory exits |
| Golden images | representative sprites and terrain composites; pixel-exact output with pinned dependencies |
| Contract | JSON schema validation, TMX/TSX parse round trip, attribution completeness |
| Integration | Tiled opens exports; Arcade loads JSON and creates expected SpriteLists and objects |
| Regression | recorded failure seeds, malformed input files, transparent/odd-size assets, incompatible animations |
| Performance | batch character builds, large-map generation, memory ceiling, cache hit/miss benchmarks |

**Initial quality gates:** 90% line coverage on core algorithms as an engineering target (not a substitute for scenario tests); 100% coverage of licence/export validation branches; no unhandled exceptions for malformed user assets; deterministic outputs under pinned environments. Establish baseline speed and memory metrics before setting strict budgets.

Use synthetic pixel-art fixtures for most tests; keep a small, explicitly licensed integration corpus. Store test seeds and expected manifests. Separate GPU-dependent Arcade tests from CI's headless suite.

## 11. Work plan and deliverables

| Phase | Estimated duration* | Deliverable | Exit criteria |
|---|---:|---|---|
| 0. Discovery and compatibility spike | 1-2 weeks | LPC sample corpus, licence matrix, Arcade/Tiled compatibility test, schema ADRs | A real TMX/JSON sample loads in Tiled and Arcade; 3 asset families documented |
| 1. Foundation and ingestion | 2-3 weeks | Package, typed models, CLI, importer, registry, audit | Deterministic imports, hashes, licence reports and malformed-input tests |
| 2. Sprite pipeline | 2-4 weeks | Composer, animations, recolouring, PNG/JSON export | Four-direction composite and frame metadata verified by golden tests |
| 3. Terrain and map IR | 2-3 weeks | Tile catalogue, adjacency rules, map schema, exporters | Round-trip sample map and valid collision/portal metadata |
| 4. World and locations | 3-5 weeks | Seeded biome/road generation, village/forest/cave templates | Reproducible, connected maps across seed test suite |
| 5. Arcade integration | 1-2 weeks | Loader adapter, demo game, animation and collisions | Playable demo traverses two linked locations |
| 6. Hardening and release | 2-3 weeks | Docs, CI, performance tests, packaging, release checklist | Clean install, audited credits, reproducible build and tagged release |

*Planning estimates for one experienced developer, not a commitment. Approximately 13-22 weeks sequentially, with scope and asset heterogeneity the main uncertainties. Overlap is possible once interfaces stabilize.

### Suggested milestone releases
- **v0.1:** Import, catalogue and licence audit.
- **v0.2:** Character composition and sprite export.
- **v0.3:** Tiled map representation, TMX/TSX/JSON exporters.
- **v0.4:** Procedural world and location generators.
- **v0.5:** Arcade playable reference integration.
- **v1.0:** Documented APIs, compatibility guarantees and hardened release.

## 12. Risks and mitigations

| Risk | Mitigation |
|---|---|
| Inconsistent LPC spritesheet conventions | Adapter registry, pinned fixture corpus, explicit animation descriptors |
| Art licence incompatibility or missing credits | Provenance graph, per-output attribution and strict release gate |
| TMX vs Arcade support mismatch | Export both TMX and JSON; run actual Arcade integration tests |
| Procedural maps are disconnected or visually poor | Constraint validation, repair passes, seed regression suite, curated templates |
| Nondeterministic exports | Stable sorting, fixed RNG, hashed inputs, canonical serialization |
| Large worlds exhaust memory | Chunk-based IR, bounded generation, lazy image loading and profiling |
| Repeated source asset changes | Pin upstream commits/archives and record hashes |
| Runtime coupled to authoring pipeline | Dependency inversion; headless core and optional Arcade adapter |

## 13. First implementation slice (recommended)

Build one vertical slice before implementing a general-purpose world engine:

1. Import one LPC terrain sheet, one object sheet and a small set of character layers, preserving licence metadata.
2. Compose one four-direction walking character into a PNG sheet and animation JSON.
3. Generate a seeded **32 x 32** village map with grass, paths, trees, a building, collision and one exit portal.
4. Export TMX/TSX plus Tiled JSON and a consolidated credits file.
5. Open the TMX in Tiled and load the JSON in a minimal Arcade 3.x demo.
6. Add golden-image tests, seed replay, connectivity assertions and export round-trip tests.

**Definition of done:** a clean checkout can run one CLI build, produce byte-stable outputs under pinned dependencies, show the character walking through the generated map in Arcade, and produce traceable credits for every included image.

## 14. Design decisions to record (ADRs)

- ADR-001: Headless engine-independent core, Arcade adapter at the edge.
- ADR-002: Canonical map IR and dual Tiled exports.
- ADR-003: Asset provenance and licence gate are mandatory.
- ADR-004: Explicit per-asset sprite animation descriptors.
- ADR-005: Deterministic seed-based hierarchical world generation.
- ADR-006: Local/pinned import before automated network acquisition.
- ADR-007: Tiled as the initial graphical editing environment.

## 15. Source references

- [LPC Collection](https://opengameart.org/content/lpc-collection)
- [Liberated Pixel Cup collection](https://opengameart.org/content/liberated-pixel-cup-0)
- [Universal LPC Character Generator](https://liberatedpixelcup.github.io/Universal-LPC-Spritesheet-Character-Generator/)
- [Universal LPC generator repository and attribution guidance](https://github.com/LiberatedPixelCup/Universal-LPC-Spritesheet-Character-Generator/tree/master)
- [Arcade 3.3.3 tilemap API](https://api.arcade.academy/en/stable/api_docs/api/tilemap.html)
- [Tiled TMX/TSX specification](https://doc.mapeditor.org/reference/tmx-map-format/)
- [Tiled documentation](https://doc.mapeditor.org/)

**Source note:** LPC collections include independently authored assets with potentially differing licensing terms. Verify each selected asset's original source and metadata before distribution. This plan is an engineering proposal, not a completed compatibility audit.
