# LPC Asset Toolkit: Implementation Plan

**Status:** Proposed architecture, pending requirements decisions  
**Target:** Python 3.12+, Arcade 3.x, Tiled-compatible exports  
**Scope:** Reusable asset pipeline, character sprites, procedural world and location maps, and Arcade runtime integration.

## 1. Confirmed requirements and non-negotiable constraints

The user has selected the following scope:

1. **Full procedural world generation:** biomes, rivers, settlements, roads, caves and dungeons, with constraint validation and reproducible seeds.
2. **Hierarchical maps:** a large overworld with linked, separate detailed maps for towns, buildings, caves and dungeons. The question-mark phrasing in the original response is interpreted as agreement with the proposed hierarchy.
3. **Full Universal LPC generator catalogue:** support all locally supplied generator assets, equipment, recolouring and animation variants, including their differing layout conventions. Compatibility is a release gate, not a promise that every asset has identical animations.
4. **Three interfaces:** public Python API, CLI, and a simple graphical viewer for sprites, tile objects and maps. Viewer is primarily for inspection and validation, not full editing.
5. **Offline/local-only acquisition:** ingest local folders, archives and checked-out repositories. No downloading, scraping, API calls or remote dependency resolution during normal asset processing.
6. **Independent package:** publish a separately versioned and distributable Python package, with optional Arcade and viewer extras.

### Explicit assumptions pending later decisions
- Desktop-oriented 2D orthogonal top-down worlds, initially 32 px logical terrain cells; support larger tile images and multi-cell objects.
- Offline *asset acquisition* does not prohibit normal dependency installation from PyPI at environment setup, but build/test runs must work offline once dependencies are installed.
- Overworld uses finite region chunks and stable location IDs; the runtime may stream chunks later.
- Viewer uses PySide6 as an optional dependency, with a headless core and no mandatory Qt installation.
- Prefer a pinned Arcade 3.x release; lock and test one specific minor version before coding the adapter.

## 2. Goals and boundaries

### Goals
1. Ingest and normalize diverse LPC tiles, objects, characters and animation layers.
2. Compose reproducible characters with validated layering, animation coverage and attribution.
3. Generate connected, playable overworlds and detailed location maps with configurable rules.
4. Export portable maps and spritesheets to standard formats and run them in Arcade.
5. Provide deterministic, testable, headless processing with clear errors and provenance.

### Non-goals for v1
- Full RPG gameplay framework, quests, combat or inventory.
- A replacement for the Tiled map editor; the viewer provides inspection, layer toggling, animation preview, diagnostics and object details.
- Automatically interpreting unannotated third-party spritesheets without an adapter; all locally supplied Universal LPC catalogue entries must instead be importable with explicit metadata or produce an actionable unsupported-entry report.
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
    viewer/          # optional PySide6 inspector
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
- **v0.2:** Complete local Universal LPC catalogue import coverage, character composition and sprite export.
- **v0.3:** Tiled map representation, TMX/TSX/JSON exporters.
- **v0.4:** Full procedural overworld and detailed town, building, cave and dungeon generators.
- **v0.5:** Arcade playable reference integration and Qt-based inspection viewer.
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

## 15. Agent execution contract and implementation tickets

The coding agent should work in small PR-sized increments. It must never claim a feature is complete without tests, example usage, schema documentation and acceptance evidence. Avoid speculative code paths and empty stubs in production modules. Use strict typing, dependency injection, and deterministic pure functions for algorithms.

### Delivery protocol for every ticket
1. Read relevant ADR, schema and fixture definitions; state assumptions in the PR description.
2. Write or update contract tests first, including invalid inputs and edge cases.
3. Implement the smallest complete feature behind a stable public interface.
4. Run formatting, lint, static type checks, unit tests and targeted integration tests.
5. Add an executable example, CLI help text and concise documentation.
6. Record benchmark deltas and regenerate golden fixtures only with an explicit reviewed reason.
7. Produce a short completion report: files changed, commands executed, tests passed, known limitations.

### Work breakdown, dependencies and acceptance

| ID | Dependency | Task | Acceptance evidence |
|---|---|---|---|
| F01 | None | Scaffold package, pyproject, optional extras, CI, lint, typing | Clean editable install and CI matrix |
| F02 | F01 | Define schema versions and immutable internal records | JSON schema snapshots, migration test |
| A01 | F02 | Local folder/ZIP/repository importer with archive safety | Malformed ZIP tests; no network requests |
| A02 | A01 | SHA-256 registry, metadata index, duplicate detection | Same input yields same manifest |
| A03 | A02 | Licence and author provenance DAG | Strict release gate and deduplicated credits |
| C01 | A02 | Universal LPC catalogue inventory and adapter discovery | Every catalogue entry classified as supported or explicit diagnostic |
| C02 | C01 | Animation/layout normalization, layer ordering | Frame-by-frame fixture coverage |
| C03 | C02 | Palette replacement and compositing | Pixel-golden RGBA tests |
| C04 | C03 | Atlas/sheet packing and animation metadata | Round-trip frame extraction |
| T01 | A02 | Tile taxonomy, Wang/adjacency rules, collision shapes | Transition and collision fixture suite |
| M01 | F02,T01 | Canonical MapDocument, WorldDocument and validators | Typed schema and serialization round trip |
| M02 | M01 | TMX/TSX/Tiled JSON writers | Open in Tiled; parse and compare semantics |
| W01 | M01 | Seed hierarchy, chunk addressing, biome/elevation/moisture | Seed determinism and chunk-boundary tests |
| W02 | W01 | Rivers, coastlines, lakes and hydrological repairs | Drainage and continuity properties |
| W03 | W02 | Settlements, roads, landmark and portal graph | Required settlement reachability |
| L01 | W03,T01 | Town and building/interior generators | Walkable door/portal connectivity |
| L02 | W03,T01 | Cave and dungeon generators | Spawn-to-exit and critical-path validation |
| V01 | C04,M02 | Optional Qt sprite/tile/map viewer | Interactive smoke test; no Qt in core install |
| R01 | C04,M02 | Arcade loader and animation adapter | Playable 2-map demo |
| H01 | All | Full offline reproducible build, packaging and docs | Clean-machine build and release checklist |

### Repository rules
- Package name proposal: `lpc-toolkit`; import name: `lpc_toolkit`; CLI entry point: `lpc`.
- Use `src/` layout, `py.typed`, semantic versioning, changelog and explicit public API exports.
- Provide dependency groups: `dev`, `arcade`, `viewer`, and `all`.
- Keep original source art out of the package wheel unless explicitly authorised; fixtures should use synthetic or licensed minimal assets.
- Use pathlib for paths; avoid process-global working-directory changes and mutable RNG globals.
- Use stable structured diagnostics with error codes, severity, asset IDs and remediation hints.
- Any algorithmic randomness must be passed an explicit RNG or a seed-derived child RNG.

## 16. Full-catalogue compatibility engineering

The Universal LPC catalogue changes and contains many independently structured animation assets. Full support must be **data-driven** and version-pinned rather than implemented as a fixed list of hard-coded filename assumptions.

### Inventory phase
1. Select a local checkout and record its exact commit hash and catalogue inventory hash.
2. Discover asset files and generator configuration, sheet definitions, palette definitions and credits metadata.
3. Produce `catalogue_inventory.json` with each source entry, declared variants, actions, directions, dimensions, palette groups and provenance.
4. Reconcile references: missing images, unreferenced images, duplicate logical IDs and ambiguous credits are explicit diagnostics.
5. Create a compatibility matrix with status `supported`, `supported_with_transform`, `incomplete_upstream`, `blocked_metadata` or `unsupported`; include a reason and test fixture for each non-supported entry.
6. Treat all importable entries in the pinned local generator checkout as the target coverage set. CI must fail if a new entry is silently ignored.

### Adapter architecture
- `CatalogueAdapter`: discovers and parses upstream metadata into canonical `AssetRecord` and `AnimationLayout` objects.
- `FrameResolver`: maps `(asset, animation, direction, frame)` to an exact image rectangle, offset and anchor.
- `CompatibilityResolver`: validates body shapes, equip slots, pose families and animation coverage; resolves intentional fallbacks.
- `LayerPlan`: ordered layers per animation/direction/frame, with conditional front/back placement.
- `PaletteTransform`: explicit swatches or masks, with non-destructive original preservation.
- `CreditResolver`: computes transitive source authors/licences for each composite.

**Coverage gate:** no silently skipped catalogue entry; 100% of entries inventoried and classified, and 100% of declared supported combinations pass structural tests. Do not demand testing every Cartesian combination of thousands of layers; use pairwise combinations plus curated critical ensembles and property tests.

## 17. Procedural generation algorithm specifications

### Seed and chunk contract
- Root seed is an unsigned 64-bit integer serialized as a decimal string.
- Child seeds derive from a stable cryptographic hash of `(root_seed, generator_schema_version, world_id, region_x, region_y, subsystem)`; do not use Python's randomized `hash()`.
- Use NumPy's `Generator(PCG64)` behind a project RNG interface and pin NumPy versions for byte-exact builds.
- Generate border-sensitive fields from global coordinates rather than independent local noise to prevent seams.
- Define chunk dimensions in tiles and stable chunk origin. Reserve one-tile or larger halos for neighbourhood rules; crop to owned region after autotiling.

### Biomes and hydrology
1. Generate global elevation, temperature and moisture fields from deterministic multi-octave noise, latitude and designer constraints.
2. Classify water, shore, mountain, forest, grassland, swamp and desert through versioned thresholds and biome priority rules.
3. Establish drainage direction for each non-ocean cell; handle sinks with documented fill/breach policy.
4. Accumulate flow, select river sources by catchment and threshold, and trace downhill channels to sea/lake.
5. Apply erosion-like visual masks only after logical hydrology is valid; never use visual autotiling as the truth of river connectivity.
6. Place bridges or fords where road paths cross water, subject to explicit crossing constraints.

### Settlements and roads
- Sample candidate settlements by biome, slope, water access, spacing and resource score; reject forbidden cells.
- Build a connectivity backbone (MST) plus optional loops; route A* over slope, biome, river and obstruction costs.
- Add deterministic repair when a settlement cannot be reached; report unsatisfiable constraints rather than dropping required settlements.
- Reserve settlement footprints and entry gates before decorating terrain.

### Dungeons and caves
- Caves: cellular automata or noise-based rock mask, component analysis, guaranteed entry-to-exit corridor, optional chambers and hazards.
- Dungeons: room-and-corridor graph with locks/keys only when reachability solver proves progression; reserve boss/treasure/exit rooms as constraints.
- Buildings: footprint templates, doors aligned to roads, interiors with object placement and traversable routes.
- Every location gets stable IDs, an entrance spawn, reciprocal portal targets and a navigation grid derived from collision data.

### Generation properties
- Deterministic replay from seed, config and pinned asset catalogue.
- Required towns and portals are connected; mandatory objectives reachable.
- River segments do not terminate arbitrarily; roads do not cross blocked water without crossings.
- No object overlap outside explicitly allowed layering; all placed assets resolve to catalogue IDs.
- Edge tiles match neighbouring chunks and map-to-map transitions are reciprocal.
- Failed constraints produce a machine-readable `GenerationFailure` with seed, phase, region, rule and attempted repairs.

## 18. Viewer specification

**Toolkit:** PySide6 optional extra. Use Qt `QGraphicsView`/`QGraphicsScene` or equivalent for pixel-perfect panning and zoom, with nearest-neighbour filtering. Keep file loading and validation in the core package; Qt widgets only render view models.

**Three tabs:**
1. **Sprites:** browse catalogue tree; select body/equipment layers; choose animation/direction; play/pause, step frames, zoom, toggle transparency grid, inspect layer order and credits.
2. **Tiles/objects:** preview tileset atlas and selected crop, inspect terrain tags, edge masks, collision polygon, dimensions, animation and provenance.
3. **Maps:** open canonical maps or Tiled exports, pan/zoom, toggle layers and collision/nav overlays, inspect objects/portals, jump between linked locations, display seed and validation errors.

**Actions:** open local project, filter/search, refresh catalogue, validate selected asset/map, export preview PNG, copy asset ID, display diagnostics. No editor, network browser or online asset downloader in v1.

**Tests:** model/view separation, keyboard shortcuts, zoom bounds, animation timing, handling missing assets, screenshot snapshots on a pinned Qt environment and a manual GPU smoke test. Viewer failure must not block headless CLI processing.

## 19. Formal export contracts

- Tiled TMX/TSX and Tiled JSON are alternate serializations of one validated map IR; use independent semantic comparison after re-parsing.
- Emit finite orthogonal maps first; add infinite/chunked Tiled maps only after an Arcade compatibility test proves the target subset.
- Layer names are stable and configurable: `Ground`, `Transitions`, `BelowObjects`, `Objects`, `AboveObjects`, `Collision`, `Triggers`.
- Place collision and portal semantics in typed custom properties and/or object layers with documented conventions.
- Resolve `firstgid` by sorted tileset IDs; handle Tiled horizontal/vertical/diagonal flip flags as unsigned 32-bit bitmasks.
- Export relative image paths; assert every referenced path exists within the output package.
- Use safe XML escaping and canonical element/attribute ordering for reproducible TMX/TSX files.
- Sprite animation JSON schema includes atlas image, named action, direction, ordered frame rects, per-frame duration, pivot and origin convention.
- The world manifest lists region map IDs, chunk coordinates, location map IDs, portals, spawn coordinates, build hash and schema version.

## 20. CI, release and measurable performance

### CI pipeline
```mermaid
flowchart LR
  A[Checkout + locked deps] --> B[Ruff / mypy]
  B --> C[Unit + property tests]
  C --> D[Golden images + schemas]
  D --> E[TMX / JSON contract tests]
  E --> F[Offline asset build]
  F --> G[Credits / licence audit]
  G --> H[Wheel + sdist + smoke install]
  H --> I[Release artifact]
```

Run core tests on Linux, Windows and macOS for supported Python versions. Use an offline CI stage with network access disabled to ensure no accidental asset downloads. Arcade GPU tests run in a dedicated integration job, not as an unconditional unit-test dependency. Publish coverage, benchmark and catalogue compatibility reports.

### Proposed benchmark gates (adjust after baseline)
- Import and index 10,000 local PNG entries in under 120 seconds on a documented 8-core workstation with SSD, excluding cold filesystem cache effects.
- Compose 100 four-direction walking character variants in under 60 seconds after asset decode cache warm-up.
- Generate a 256 x 256 logical-cell overworld region and one 64 x 64 location within 15 seconds, excluding image export, on the reference workstation.
- Peak memory below 2 GiB for a single-region build under the benchmark fixture.
- For 100 sampled seeds, no invalid required portal links or unreachable required exits; run larger seed sweeps nightly.

These are **initial engineering targets**, not measured claims. Capture CPU, RAM, OS, dependency lock, corpus size and cache state with every benchmark.

### Release checklist
- All declared catalogue entries classified; no unresolved blocking compatibility diagnostics.
- Every distributed derivative has traceable provenance and required credits.
- CLI, API and viewer documented; offline build demonstrated.
- TMX opens in Tiled; JSON loads in pinned Arcade; character animations render correctly.
- Reproducible wheel/sdist build, changelog, migration notes and sample game included.

## 21. Agent kickoff instructions

**First coding task:** implement F01 and F02, then a proof-of-concept A01/C01 inventory using a user-supplied local Universal LPC checkout. Do not fabricate a sample catalogue or fetch assets automatically. If the checkout is absent, implement synthetic fixtures and a documented local import command, then report that full catalogue validation remains blocked pending local assets.

**Required first PR output:** package skeleton, `pyproject.toml`, `README.md`, architecture decision records, schema definitions, CLI skeleton with working `--help`, synthetic fixture importer, tests and CI. Do not start world generation before asset identity, provenance and map schemas are stable.

**End-to-end demonstration target:** a root-seeded overworld with at least two biomes, one river, two connected settlements, a village interior and a cave/dungeon; a full-catalogue-compatible character composition recipe; dual Tiled exports; a working Arcade navigation demo; a viewer that can inspect each output; and a strict credits manifest.

## 22. Source references

- [LPC Collection](https://opengameart.org/content/lpc-collection)
- [Liberated Pixel Cup collection](https://opengameart.org/content/liberated-pixel-cup-0)
- [Universal LPC Character Generator](https://liberatedpixelcup.github.io/Universal-LPC-Spritesheet-Character-Generator/)
- [Universal LPC generator repository and attribution guidance](https://github.com/LiberatedPixelCup/Universal-LPC-Spritesheet-Character-Generator/tree/master)
- [Arcade 3.3.3 tilemap API](https://api.arcade.academy/en/stable/api_docs/api/tilemap.html)
- [Tiled TMX/TSX specification](https://doc.mapeditor.org/reference/tmx-map-format/)
- [Tiled documentation](https://doc.mapeditor.org/)

**Source note:** LPC collections include independently authored assets with potentially differing licensing terms. Verify each selected asset's original source and metadata before distribution. This plan is an engineering proposal, not a completed compatibility audit.
