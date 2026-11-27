# ZERO

**A modular, simulation-driven game platform where a mission defines an experience, not its own engine.**

ZERO is a 3D action and simulation platform built around a reusable runtime. The game owns the world, the body, the physics, and the consequences. Missions decide what those systems mean for a player. Official releases and community creators work on the same foundation, so a new experience is a new composition of proven capabilities rather than a new game underneath it.

## The design thesis

Conventional games treat missions as content inside one fixed engine. ZERO reverses that relationship. The runtime provides movement, perception, interaction, physics, physiology, artificial intelligence, and mission execution. Each mission requests the capabilities it needs and defines its own world, objectives, constraints, and interface.

This boundary is the point. A creator can make a stealth escape, a covert assignment, a police pursuit, a rescue operation, or a survival scenario without rebuilding character control, collision, injury, animation, or AI. The simulation determines what physically happens; the mission interprets that outcome for its own objectives.

## Products and authoring

**ZERO Game** is the player-facing Android application and its runtime. It renders the world, simulates characters, objects, and environments, executes missions, manages local saves and installed content, and presents controls that change with what the player can actually do. It is designed to run offline.

**ZERO Creator** is a Godot `EditorPlugin` written in GDScript and the v1 authoring environment. It adds a `ZERO CREATOR` section to the existing editor: mission and player configuration, capabilities, cameras and views, objectives and event graphs, AI and physics configuration, UI and controls, multiplayer configuration, mission testing, validation and export. It reuses Godot's viewport, scene hierarchy, inspector, animation tools, asset importing and physics inspection rather than becoming a second engine or a second simulation. A separate standalone Mission Studio is deferred; Godot is the first supported authoring environment, not a requirement of the mission package format.

**ZERO Mission Ecosystem** is the distribution layer for official and community missions. It carries discovery, descriptions, versions, compatibility information, updates, attribution, and moderation. It is a convenience for players, not a dependency: an installed mission launches without contacting a service.

## What makes ZERO different

- **Reusable capabilities.** Movement, stealth, driving, interaction, injury, medical treatment, hacking, investigation, and AI are modules missions request. Each declares a common contract — capability ID, version, dependencies, configuration schema, actions, events, lifecycle, save interface, network interface, resource budget and permissions — and authoritative state stays with its simulation owner. Nothing is copied into a mission to make it work.
- **A player-owned character.** The Avatar / Character Profile is persistent player identity, separate from every mission. Missions bind the active profile and may apply temporary equipment, outfit, and condition policies, but never replace or persist a different character. The Humanoid Rig Contract lets female and male avatars differ in appearance while sharing the same gameplay animations, equipment attachment points, and physics conventions.
- **Simulation-owned truth.** Physiology owns injury and consciousness, physics owns physical outcomes, and the mission owns objectives. Presentation reads that state; it never decides it. A visual cue never stands in for an actual consequence.
- **Anatomical consequences.** Damage is specific to body regions rather than a single health value. Bleeding, pain, impaired movement, and treatment have distinct effects, so what happens to a character changes the options still available to them.
- **Presentation-only cameras.** Third-person, first-person, side-on / 2.5D, vehicle chase, cockpit and top-down profiles change framing and interface through a stable contract. A different camera never creates a new gameplay system.
- **Mission isolation.** Every mission runs in its own context with its own entities, events, saves, resources, and capability set. Player identity lives outside that namespace, and mission-applied avatar changes are reverted on unload. One mission cannot alter another mission's progress or global engine state, and content has no unrestricted access to the device or network.
- **Offline-first delivery, with declared execution modes.** The game is a signed installable Android APK. Built-in missions and missions already installed play without an account, a download, or a connection under `LocalAuthority`. Online play is a declared mode under `NetworkAuthority`, with an authoritative server; there is no matchmaking, dedicated server infrastructure, or account backend in v1.
- **One contract between authoring and runtime.** Shared mission schemas, capability definitions, and asset conventions mean a mission tested in the Godot editor behaves the same way on the phone. Mission packages are ZIP-compatible `.zero-mission` archives with a JSON definition and JSON Schema validation; editor-plugin GDScript is authoring-time only and never packaged as mission content.
- **Scalable fidelity.** Simulation detail is tiered by relevance: what the player is doing runs at full fidelity, nearby activity at moderate detail, and distant or dormant systems at lower cost. Complexity is matched to the device instead of assumed.
- **A community platform.** Creators combine supported capabilities into new experiences using the same systems as official missions, with packages validated before they become playable. Advanced capabilities go through a reviewed SDK interface; arbitrary native code stays out of ordinary mission packages.

## Technical foundation

The runtime is pinned to Godot 4.7.2 stable with gameplay written in GDScript; Godot 4.8 beta is rejected as a production baseline, and the Compatibility renderer remains a candidate pending device validation. glTF 2.0 / GLB is the canonical interchange for scene structure, meshes, materials, animations, and skins. Blender is optional, used where helpful to produce real 3D geometry rather than as a project dependency. Signed Android builds and direct installation use the Android SDK and ADB, with no Google Play account or AAB. Across the game, the Creator plugin, and the ecosystem, the durable pieces are shared schemas, capability definitions, asset conventions, and versioned contracts, with clear ownership of state and controlled interfaces between systems.

## The first reference experience

**Building Escape** is the first playable vertical slice and the reference implementation of the platform. An ordinary civilian, not a trained soldier, is trapped in a building while one or two pursuers search for them. The player observes patrols, moves and hides, opens doors, moves furniture, uses objects as distractions, solves environmental puzzles, and escapes by one of two routes. Shooting is not the answer.

The slice is deliberately small, but it exercises the architecture end to end: a convincing human character; walking, running, crouching, and hiding; natural interaction with objects that have meaningful weight and collision; intelligent pursuit; basic injury and physiological consequences; contextual touchscreen controls; offline execution; and mission loading through the same framework intended for community content. It demonstrates the platform rather than bypassing it.

## The long-term ambition

ZERO is not a catalogue of levels. The ambition is a platform where new experiences are built from reusable simulation capabilities, where the first mission and a community mission are made with the same tools and contracts, and where adding an experience does not mean rebuilding the engine underneath it. The measure of the platform is how little new foundation work a new idea requires.

## A note on realism

ZERO aims for believable simulation, not scientific completeness. Injury, blood loss, pain, consciousness, and treatment are modelled at a level that makes consequences consistent and legible; physiology is not a complete clinical model. Physics makes weight, friction, and momentum matter without molecular simulation. The goal is a world whose reactions a player can understand and trust. Science and chemistry puzzles use abstract, fictionalized reactions and conditions, never real explosive formulations, precursor lists or construction instructions. This is a game simulation, not medical training.

Detailed design and engineering decisions are recorded in [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).
