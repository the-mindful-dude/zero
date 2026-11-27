# ZERO Mission Specification

Document version: 1.0.0
Date: 2026-11-27
Document type: Authoritative design specification. It defines intended contracts and constraints; it does not assert that any code, tool or package exists.
Scope: mission composition, player-avatar binding, lifecycle, presentation profiles, execution modes, `.zero-mission` package format, installation, isolation and extension boundaries.

**A mission defines an experience, not its own engine.** It composes declared capabilities, world content, objectives and rules through controlled runtime interfaces. It never supplies its own movement, physics, physiology, animation, input mapping or AI, and it never contains unrestricted executable code.

All requirements in this document are design contracts for implementation. Code blocks are **illustrative** unless explicitly described as normative layout; they are not validated schemas and do not imply current support.

## Relationship to other documents

- `AGENTS.md` is the authoritative agent contract and source of the non-negotiable rules. If this specification conflicts with it, stop and ask for confirmation; after confirmation, `AGENTS.md` wins.
- [`ARCHITECTURE.md`](ARCHITECTURE.md) is the detailed architecture and design reference; this specification sharpens the mission-facing contracts without replacing it.
- `todos/TODO.md` is tracked implementation work; it does not define contracts.
- `README.md` is the public project overview.
- Sibling specification: [`CAPABILITY_API.md`](CAPABILITY_API.md) defines the capability contract that missions declare and configure.

## 1. Mission as composition

A mission is a portable, versioned collection of content and declarative rules executed by the shared ZERO runtime. It is **not** an independent application and **not** executable code. A package contains content, configuration, objectives, event graphs, state graphs and validated references to approved capabilities.

A mission defines:

- Identity and metadata.
- World and environment.
- Starting conditions, spawns and entity placement.
- NPC placement and configuration.
- The capability list it activates and each capability's configuration.
- Objectives, events, triggers and state-graph transitions.
- Mission rules, restrictions and UI/audio configuration.
- Save-state requirements and completion/failure conditions.

A mission must not:

- Own, copy or directly modify global engine state or another mission's state.
- Implement a copy of a core gameplay or simulation system.
- Activate a capability it has not declared.
- Decide gameplay outcomes from presentation effects; simulation state owns the truth and the mission interprets outcomes for objectives.
- Access the OS, local files or network outside explicitly granted, validated interfaces.

Each mission receives its own world context, entity namespace, event namespace, save namespace, objective state, configuration, resource ownership and capability activation list. A failed mission or failed capability must produce a controlled diagnostic without corrupting another mission or global player data.

### Mission identity

Identity is composite and namespaced: `creatorId::missionId::majorVersion`. Install-time collision rejection is mandatory. Saves are keyed by that composite namespace. Updates preserve the save namespace; a major-version change creates a new namespace and requires explicit migration or preservation of the old save. If migration is impossible, the load or update is rejected with a structured diagnostic and player progress is never silently discarded.

## 2. Player avatar binding and identity ownership

The player character is a persistent, player-owned Avatar / Character Profile that exists independently of missions. The mission runtime requests the active avatar through an interface; the identifier below is **illustrative** of that interface contract:

`var player_character = avatar_provider.get_active_avatar()`

A mission must not load, define or substitute its own player character definition. Binding is declared through the player configuration as `avatar_binding: active_profile` (written in JSON as the key/value pair shown below). **Illustrative** player configuration from the user vision:

```json
{
  "player": {
    "avatar_binding": "active_profile",
    "spawn_point": "player_spawn",
    "equipment_policy": "mission_rules"
  }
}
```

The rule is absolute: **a mission never replaces player identity.** A mission may define starting location, outfit restrictions, equipment and weapon availability, inventory restrictions, character movement restrictions and temporary mission conditions. It must not silently replace the selected character. Female and male avatar models may differ in body shape, proportions, clothing and appearance while sharing the same gameplay animation interfaces.

Outfit, equipment and temporary conditions applied by a mission to the player-owned avatar are **mission-scoped policies**: they apply only inside that mission context and are reverted on mission unload. Only the Player and Avatar layer (L1) may write persistent profile data. A mission never silently persists identity or character changes; ownership of identity and persistent character data remains with the player-owned profile.

The Humanoid Rig Contract is an engine-level compatibility contract for supported player avatars: required skeleton structure, bone naming conventions, root and character orientation, animation retargeting rules, standard locomotion animations, interaction animation requirements, equipment attachment points and physics/collision conventions. It prevents per-mission character animation and allows perspective changes without an identity change.

In online execution, each participant brings their own permitted avatar; a mission controls roles and permitted actions, not identity.

## 3. Mission lifecycle

The runtime owns mission lifecycle and coordination. The intended sequence is:

1. **Initialise:** discover the package, validate it, resolve dependencies, load configuration and create an isolated mission context.
2. **Bind the player:** request the active avatar through the avatar provider; never load a mission-owned player character.
3. **Capability activation:** activate only declared capabilities, in dependency order, with validated configuration and declared input actions/UI contributions. A failed activation produces a controlled error.
4. **World setup:** load the world and environment, place entities and NPCs, and apply starting conditions.
5. **Objective tracking and events:** initialise objective state, event subscriptions and the state graph in the mission's own namespaces.
6. **Simulation start:** run under the centrally assigned fidelity tiers; the mission supplies mission importance and presentation supplies visibility, while simulation systems expose fidelity interfaces.
7. **Execution:** mission logic reacts to simulation outcomes, records progress and handles state transitions. Presentation consumes simulation state; it never decides injury, unconsciousness or death.
8. **Save:** write only inside the mission save namespace keyed by the composite mission identity. Player data, character data and package content remain separate.
9. **Completion or failure:** evaluate the declared conditions, resolve the outcome from simulation state and emit a structured result.
10. **Cleanup and unload:** revert mission-applied outfit, equipment and temporary conditions on the avatar, release every mission-owned resource, entity, event subscription, input mapping, UI contribution and capability activation, and destroy the mission context. A mission must leave no state, subscriptions, entities or resources behind after unload, and no mission path may write persistent profile data.

The runtime, not the mission, resolves dependencies, coordinates capability lifecycle, enforces budgets and owns diagnostics.

## 4. Camera and presentation profiles

Camera/presentation systems are separate from gameplay capabilities. A mission selects a supported presentation profile:

- Third-person (exploration/action).
- First-person (immersive simulation).
- Side-on / 2.5D (fighting/platform).
- Vehicle chase (racing/pursuit).
- Cockpit (vehicle simulation).
- Top-down (tactical/puzzle).

Profiles are **presentation-only**: they change framing and interface, not gameplay rules, simulation authority or available actions. A different camera does not create a new gameplay system. The profile interface must be stable so future camera types can be added without rewriting the mission runtime, and presentation must continue to read simulation state as the source of truth.

## 5. Execution modes and authority

A mission declares offline execution, online execution or both. Multiplayer is an execution mode of the same mission framework, not a separate mission architecture. **Illustrative** declaration from the user vision:

```json
{
  "execution": {
    "modes": ["offline", "online"],
    "maximum_players": 8,
    "network_model": "server_authoritative"
  }
}
```

Gameplay systems depend on the `SimulationAuthority` abstraction, not on a concrete network implementation:

- `LocalAuthority` (offline): the player's device owns simulation. Installed missions play with no account, internet connection, server or multiplayer connection.
- `NetworkAuthority` (online): an authoritative server owns position validation, combat outcomes, injury calculations, inventory changes, objective completion, vehicle state and match results. Clients send input intentions and receive authoritative state; trusting clients would invite cheating and desynchronisation.

Physiology computes injury consequences under either mode; online, the server owns the final injury state. Entity network identities, ownership, state serialization and replication interfaces are part of the early design contract, not a later retrofit.

**Explicit v1 boundary:** no matchmaking, dedicated server infrastructure or account backends for the first offline release. Network access is non-grantable in the first runtime; future online missions require explicit user consent and allowlisted domains. Offline gameplay never depends on distribution or network services.

## 6. `.zero-mission` package format

A mission is a single installable `mission-name.zero-mission` package: a versioned, ZIP-compatible archive with the `.zero-mission` extension. **Illustrative layout** (the directory names and file roles are normative; the mission name is an example), reproduced from the user vision:

```text
laboratory_escape.zero-mission
├── manifest.json
├── mission.json
├── world/{level.glb, environment.json}
├── entities/{objects/, npcs/, vehicles/}
├── capabilities/configurations/
├── logic/{objectives.json, events.json, state_graph.json}
├── presentation/{camera.json, ui.json}
├── audio/
├── textures/
├── localization/
├── thumbnails/
└── integrity/hashes.json
```

`world/level.glb` is the canonical glTF 2.0 / GLB interchange for scene structure, meshes, materials, animations and skins. `mission.json` is the declarative entry point; it must contain an objective/event graph and must not be executable script.

JSON is the canonical machine-readable mission definition; JSON Schema validates structure before installation and load. The real schema must define exact version ranges, dependency requirements, compatibility rules and supported execution modes. Invalid structure or references are rejected before execution.

**Illustrative manifest** from the user vision (not a validated schema example):

```json
{
  "format": "zero-mission",
  "format_version": "1.0.0",
  "id": "creator.laboratory_escape",
  "name": "Laboratory Escape",
  "version": "1.0.0",
  "runtime": { "minimum_version": "1.0.0" },
  "player": { "avatar_binding": "active_profile" },
  "presentation": { "camera_profile": "first_person" },
  "execution": { "modes": ["offline", "online"], "maximum_players": 4 },
  "capabilities": ["character.locomotion", "character.interaction", "physics.objects", "chemistry.puzzle", "inventory"],
  "entry_point": "mission.json"
}
```

The illustrative manifest's `id` string does not override the identity rule in section 1; the real schema must define how the manifest fields map to the composite `creatorId::missionId::majorVersion` namespace.

The bundled default **Building Escape** mission must use exactly this format and the same loader as community missions. It is the reference implementation of the framework, not an exception to it.

## 7. Installation

The nine installation steps are:

1. Find the mission.
2. Download the package.
3. Verify integrity.
4. Check runtime compatibility.
5. Check capabilities.
6. Check assets/dependencies.
7. Validate configuration and references.
8. Install into the mission library.
9. Launch offline where supported.

Installation is transactional: the package is staged, checked, safely extracted and only then committed. Incomplete or invalid packages never become active or playable. Installation must never destroy player progress; updates support compatibility checks and rollback, and a major-version change follows the identity/migration rule in section 1.

## 8. Save, data and isolation boundaries

Progress is stored separately from package content. Player settings, installed missions and local progress, character data, mission data, capability data, engine data and distribution metadata are distinct categories with single authoritative owners; mission updates never overwrite player progress.

Isolation applies to world context, entities, events, saves, objectives, configuration, resources, capability activation and network state. Offline missions never require network access; a failure in one mission must not affect another mission or global player data. Scalability, tiered fidelity, central budget enforcement, degradation tiers and the Android performance targets remain binding as defined in `AGENTS.md` and detailed in [`ARCHITECTURE.md`](ARCHITECTURE.md); this specification does not redefine them.

## 9. Extension boundaries and content safety

Three extensibility levels are defined:

1. **Mission configuration:** select existing capabilities, configure them, place objects and characters, and build objectives and rules. No programming.
2. **Mission logic:** visual event graphs, state machines and approved actions (for example: door mechanism → power supply → puzzle condition → escape objective).
3. **Advanced capability development:** experienced developers create new capabilities through an approved SDK/extension interface with compatibility checks, security restrictions, testing and platform validation.

Arbitrary native code stays out of ordinary mission packages. Advanced extensions are **not** ordinary mission packages: they are separately reviewed, versioned and distributed through trusted channels. Restricted portable scripting is a later investigation, not a v1 feature. Editor-plugin GDScript (the `EditorPlugin` used for authoring) is **authoring-time only** and is never packaged or executed as mission content. Godot is the first supported authoring environment, not a requirement of the package format; other tools may export into this format later but cannot submit an arbitrary game as a mission.

**Science-puzzle safety:** chemistry or science puzzles must use abstract, fictionalized reactions and conditions. No real explosive formulations, precursor lists or construction instructions may appear in mission content, documentation examples or capability configuration.

## 10. Retained security contract

The following constraints are carried forward unchanged and apply to every package and capability reference:

- **Permissions — deny-by-default.** Grantable-by-default basics: audio playback, haptics, localized assets, save within the mission namespace and read of packaged allowlisted assets. Non-grantable in the first runtime: native code, OS commands, process spawning, unrestricted filesystem access, unrestricted network, raw sockets, arbitrary `res://`/`user://` writes and user save data outside the mission namespace. The package manager / runtime validator is the grantor; any grantable permission beyond defaults requires manifest declaration and user consent at install or first activation.
- **Extraction limits — enforced by the installer, never from package-declared size:** compressed <= 250 MB, uncompressed <= 750 MB, at most 10,000 files, maximum path depth 16, maximum decompression ratio 100:1; reject absolute paths, `..` traversal, symlinks and hardlinks.
- **Trust anchor — hashes detect corruption only; they do not prove creator identity.** Expected digests come from a signed distribution catalog or a local install record, never solely from the package's self-reported `integrity/hashes.json`. Official signatures use a root key embedded in the runtime (proposed SHA-256 hashes and Ed25519 or ECDSA P-256 signatures); key rotation uses a signed key manifest. Unsigned community packages are labeled unauthenticated and receive corruption checks only.
- **Script-bearing format denylist:** reject `.gd`, `.gdc`, `.gdextension`, `.so`, `.dll`, `.exe`, `.apk`, `.jar`, `.py`, `.js` execution, script-bearing `.tscn`/`.tres`, shaders as executable content and arbitrary `res://`/`user://` references. Packaged asset extensions use an allowlist.
- **Local verification:** "installed package verification" is a local integrity check and must not require an online service for offline missions.
- **Migration failure:** reject the mission load or update with a structured diagnostic; never silently discard player progress.
