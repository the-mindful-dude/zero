# ZERO — Platform Vision and Technical Architecture

Document type: Architecture specification — vision, contracts and constraints. It is not a record of implementation status.
Scope: product definition, simulation design, mission platform, creator tooling, content format, toolchain reference and roadmap.

ZERO is not a conventional 3D game with a collection of missions. It is **a modular, simulation-driven game platform with an extensible mission ecosystem**.

The game provides the underlying world simulation, character systems, physics, artificial intelligence, interaction framework and rendering. Missions use those systems to create different experiences. Creators use a separate desktop application to construct, configure, test and package missions. Players install those packages into the mobile game and play them.

Three distinct products:

1. **ZERO Game:** The Android game and its runtime.
2. **ZERO Mission Studio:** A desktop application for building and testing missions.
3. **ZERO Mission Ecosystem:** A distribution system for official and community-created missions.

Core principle:

**A mission should define an experience, not implement its own game engine.**

A creator should be able to make a building escape, a covert assignment, a police pursuit, a survival scenario or a complex rescue simulation without rebuilding character movement, physics, health, animation, controls, inventory or AI from scratch.

Qualification: no architecture can be perfectly future-proof. The objective is strict boundaries, stable interfaces, replaceable subsystems, versioned contracts and measurable performance limits so the platform can evolve without repeatedly rewriting its foundation. Scalability, isolation and the rule that **simulation owns the truth** are primary design constraints, not later optimizations.

## 1. Product definition

ZERO is a modular, mission-driven 3D simulation and action game platform focused on believable human behaviour, physical interactions, environmental systems, survival, decision-making and player-created experiences.

Unlike a conventional game where the developer determines every available experience, ZERO is designed around an extensible mission framework.

The official game provides a core runtime and a collection of reusable simulation capabilities. Official developers and community creators use those capabilities to construct independent missions with different environments, objectives, mechanics, rules, interfaces and gameplay experiences.

A mission can be a stealth escape, a secret assignment, a police pursuit, a rescue operation, a survival scenario, an investigation, a technical operation or something entirely different.

The game must not force every mission into one genre or control scheme.

### Product principles

- Simulation before arbitrary game abstractions.
- Reusable systems instead of mission-specific implementations.
- Modular capabilities instead of a monolithic gameplay controller.
- Believable consequences instead of conventional health bars and life counters.
- Player freedom within clearly defined physical and mission rules.
- Offline play as a first-class feature.
- Community-created content as a fundamental part of the platform.
- Strong separation between the game runtime, mission content and creator tools.
- Performance and scalability designed into the architecture rather than added later.

## 2. The three products

### 2.1 ZERO Game

The game is the player-facing application, initially targeting Android.

It provides:

- The 3D rendering environment.
- Character and NPC simulation.
- Physics and collision.
- Human movement and interaction.
- Environmental simulation.
- Artificial intelligence.
- Inventory and equipment.
- Medical and physiological simulation.
- Mission execution.
- Dynamic controls and interfaces.
- Local saves and mission progress.
- Mission installation and management.

The game should operate offline for built-in missions and for community missions already installed and not requiring online services.

### 2.2 ZERO Mission Studio

Mission construction happens in a separate desktop application, not through a complicated mission editor inside the Android game.

Responsibilities:

- Creating mission projects.
- Building environments and assembling levels.
- Importing and organizing 3D assets.
- Placing characters, NPCs, objects, vehicles and environmental elements.
- Configuring physics properties.
- Defining objectives and mission progression.
- Configuring AI behaviour.
- Selecting capabilities.
- Defining interactions.
- Designing mission-specific controls and interfaces.
- Configuring events, triggers and conditions.
- Creating puzzles and simulation challenges.
- Previewing and testing missions.
- Running validation and performance checks.
- Packaging and exporting installable missions.

The editor should provide both visual tools and structured configuration. A creator should not need to write code to build an ordinary mission. Advanced creators may eventually receive a controlled scripting or visual-logic environment, but the basic workflow must be accessible through editor tools.

**The editor is a separate application built on shared ZERO schemas, asset standards and runtime contracts. It must not be a completely separate implementation of the game simulation.**

### 2.3 ZERO Mission Ecosystem

The ecosystem handles distribution of mission packages.

It may eventually include:

- Official missions.
- Community missions.
- Creator profiles.
- Mission descriptions and screenshots.
- Version histories.
- Ratings and reviews.
- Mission categories and tags.
- Download and installation.
- Updates.
- Dependencies.
- Compatibility information.
- Creator attribution.
- Reporting and moderation.

The distribution service must not be required for offline gameplay. The game must be able to launch an already-installed mission without contacting a server.

## 3. Core game architecture

The architecture is divided into independently testable layers.

### 3.1 Platform layer

Responsible for platform-specific functionality:

- Android lifecycle.
- Input device detection.
- Touch input.
- File access.
- Audio devices.
- Display configuration.
- Local storage.
- Network connectivity.
- Permissions.
- Device performance information.

Platform-specific code must not leak into mission logic or simulation systems.

### 3.2 Core runtime layer

Owns:

- Game lifecycle.
- Scene and world loading.
- Entity management.
- Component registration.
- Event dispatching.
- Time management.
- Simulation scheduling.
- Resource management.
- Save/load coordination.
- Capability registration.
- Mission lifecycle.
- Runtime diagnostics.

The core runtime knows how to load and coordinate capabilities without knowing every capability's internal implementation.

### 3.3 Simulation layer

Implements reusable real-world-inspired behaviour:

- Physics.
- Character locomotion.
- Human physiology.
- Object manipulation.
- Environmental conditions.
- Vehicle dynamics.
- Perception and detection.
- Audio propagation.
- AI decision-making.
- Damage and injury.
- Medical treatment.
- Puzzles and mechanisms.

Simulation systems are independent of mission-specific objectives. Physics does not know that a mission requires pushing a cabinet in front of a door; it simulates mass, contact and interaction. The mission defines the objective; the simulation determines the physical outcome.

### 3.4 Gameplay capability layer

Capabilities expose reusable gameplay functionality to missions:

- On-foot movement.
- Stealth.
- Combat.
- Driving.
- Climbing.
- Swimming.
- Hacking.
- Medical treatment.
- Investigation.
- Equipment usage.
- Communication.
- Object manipulation.

A capability has a stable interface, explicit dependencies, lifecycle management, configuration schema and resource limits. **A capability is a stateless activation/configuration façade over simulation interfaces; it never owns, duplicates or writes authoritative state.** The owning simulation subsystem remains the single source of truth.

### 3.5 Mission runtime layer

Loads and coordinates a particular mission:

- Mission initialization.
- Capability activation.
- Mission configuration.
- World setup.
- Objective tracking.
- Mission events.
- Mission-specific UI.
- Mission completion.
- Mission failure.
- Mission save state.
- Cleanup and unloading.

A mission must not own or directly modify global engine state.

### 3.6 Presentation layer

Handles what the player sees and hears:

- Character animation.
- Camera systems.
- Lighting.
- Rendering.
- HUD.
- Contextual interaction prompts.
- Audio.
- Visual injury indicators.
- Accessibility settings.
- Touchscreen controls.

Presentation consumes simulation state; it never becomes the source of truth for gameplay. Visual injury reflects physiology/damage state.

## 4. Character simulation

The character is a simulated human entity, not simply a model that can move, shoot and receive damage.

### 4.1 Locomotion

Support:

- Walking.
- Running.
- Sprinting.
- Crouching.
- Crawling.
- Jumping.
- Falling.
- Landing.
- Climbing.
- Stepping over obstacles.
- Moving through narrow spaces.
- Leaning.
- Turning.
- Sitting.
- Standing up.
- Prone movement.
- Swimming, when supported.

Movement accounts for environmental conditions and character state. Serious leg injury, heavy carrying and exhaustion must change movement performance.

### 4.2 Physical interaction

Contextual actions:

- Open and close doors.
- Lock and unlock doors.
- Push and pull objects.
- Pick up and drop objects.
- Carry objects.
- Drag objects.
- Climb through windows.
- Operate switches.
- Use tools.
- Search containers.
- Inspect objects.
- Move furniture.
- Hide behind objects.
- Enter and exit vehicles.
- Operate machinery.
- Manipulate mechanisms.

Use interaction affordances: objects declare supported interactions, conditions and simulation effects. Characters do not receive arbitrary interactions merely because a mission creator placed a button on screen.

### 4.3 Animation and body mechanics

Animation connects to actual character state:

- Locomotion blending.
- Directional movement.
- Body orientation.
- Hand and foot placement.
- Inverse kinematics.
- Object attachment.
- Interaction animations.
- Recovery animations.
- Staggering.
- Limping.
- Pain responses.
- Falling.
- Getting up.
- Injury-dependent movement.
- Contextual transitions.

Use authored animation, procedural adjustment and physics interaction where each is most appropriate. Full physical animation simulation is not required for every action.

## 5. Human physiology and injury simulation

A defining system of ZERO. Avoid conventional health bars, life chips and instant healing items as the foundation of damage. The character has an internal physiological state. Physiology owns that state; presentation only reflects it.

### 5.1 Body regions

Structured anatomical regions:

- Head.
- Neck.
- Chest.
- Abdomen.
- Back.
- Pelvis.
- Left and right shoulders.
- Left and right arms.
- Left and right hands.
- Left and right thighs.
- Left and right lower legs.
- Left and right feet.

Each region holds injury records, functional limitations and relevant physiological effects.

### 5.2 Injury model

Injury types:

- Cuts.
- Lacerations.
- Penetrating wounds.
- Blunt trauma.
- Fractures.
- Burns.
- Sprains.
- Dislocations.
- Concussions.
- Internal injuries.
- Soft-tissue damage.

Injury records include:

- Anatomical location.
- Injury classification.
- Severity.
- Cause.
- Time of occurrence.
- Bleeding characteristics.
- Pain effects.
- Functional impairment.
- Infection risk, where relevant.
- Treatment history.
- Recovery state.

Never reduce injury to a single numerical damage value.

### 5.3 Blood loss and circulation

Simulate changing physiological condition:

- Active bleeding.
- Accumulated blood loss.
- Circulatory condition.
- Weakness.
- Dizziness.
- Reduced coordination.
- Altered perception.
- Loss of consciousness.
- Critical deterioration.
- Death.

Different injuries produce different effects. A superficial wound must not behave like a major vascular injury. Use medically informed abstraction, not a claim of complete clinical simulation.

### 5.4 Pain and consciousness

Pain effects:

- Disrupted movement.
- Reduced concentration.
- Slower interactions.
- Difficulty aiming.
- Involuntary reactions.
- Changes in breathing.
- Impaired decision-making.
- Difficulty maintaining balance.

Consciousness is separate from pain:

- Alert.
- Distressed.
- Disoriented.
- Confused.
- Unconscious.
- Recovering.
- Dead.

### 5.5 Other physiological conditions

Eventually support fatigue, exhaustion, dehydration, temperature stress, respiratory distress, oxygen deprivation, shock, infection, sleep deprivation and stress responses. Introduce according to gameplay requirements and available fidelity.

### 5.6 Death

Death is a real terminal state, not an animation followed by health reset. Distinguish:

- Critical condition.
- Unconsciousness.
- Recoverable injury.
- Irreversible physiological failure.
- Death.

Mission configuration determines consequences: mission failure, checkpoint restart, permanent character loss, persistent campaign consequences or recovery by another character in multiplayer. Never arbitrarily revive a dead character unless the mission explicitly defines a fictional mechanic permitting it.

### 5.7 Medical treatment

Categories:

- Assessment.
- Wound care.
- Bleeding control.
- Stabilization.
- Immobilization.
- Medication effects.
- Recovery.
- Medical equipment usage.

Treatment has preconditions, required equipment, time costs, limitations, risks, expected effects and follow-up requirements. Treatment must not magically remove injuries. Stabilizing may prevent deterioration without restoring normal movement.

Medical behaviour must be researched and reviewed by qualified medical subject-matter experts before being advertised as clinically accurate. ZERO is a game simulation, not medical training or treatment.

## 6. Physical world simulation

### 6.1 Mass and weight

Object properties:

- Mass.
- Dimensions.
- Center of mass.
- Friction.
- Material.
- Collision shape.
- Mobility.
- Structural strength.

A heavy cabinet requires more effort than a lightweight chair. A small object must not stop a moving vehicle. An unstable object can tip when its center of mass moves beyond its support area.

### 6.2 Force and movement

Support pushing, pulling, lifting, carrying, dragging, falling, sliding, rolling, tipping, impact and breaking. Consider character strength, object mass, leverage and contact points.

### 6.3 Materials and structural behaviour

Materials include wood, metal, glass, concrete, fabric, plastic and rubber. They can affect weight, friction, sound, resistance, breakage, heat transfer and damage response. Not every object needs detailed material simulation; provide configurable fidelity levels.

### 6.4 Environmental systems

Potential systems: lighting, shadows, visibility, sound propagation, weather, wind, temperature, smoke, fire, water, electricity and mechanical systems. Expose consistent interfaces so missions activate only what they require.

## 7. Puzzles and mechanisms

Puzzles use the same simulation and interaction systems as the rest of the game.

Examples:

- Moving weights to balance a mechanism.
- Redirecting power through switches.
- Finding a physical key.
- Opening a locked mechanism.
- Aligning objects.
- Operating machinery.
- Restoring a power supply.
- Manipulating pressure or fluid systems.
- Identifying a sound or visual clue.
- Solving spatial or logical problems.

Puzzles should not be disconnected minigames. A player may move a heavy object to reach a high switch; the object has real mass, collision and friction. Mission Studio offers puzzle templates and a general-purpose mechanism system.

## 8. AI and NPC behaviour

NPCs have perception, internal state, goals and decision-making.

### 8.1 Perception

NPCs may detect visual movement, noise, light changes, open doors, missing objects, evidence, other characters and environmental disturbances. Detection depends on visibility, distance, obstructions, sound level and NPC state.

### 8.2 Behaviour

NPCs can patrol, investigate, search, follow, chase, hide, flee, guard, communicate, coordinate, respond to injuries, call for assistance and react to environmental changes.

### 8.3 AI architecture

Separate perception, memory, decision-making, navigation, action execution and social/communication behaviour. Creators configure reusable behaviour templates and visual tools. No completely custom AI implementation per mission.

## 9. Capability system

Capabilities are reusable gameplay modules missions request. **A capability is a stateless activation/configuration façade over simulation interfaces: it activates, configures and exposes actions and UI, but never owns, duplicates or writes authoritative state.** The owning simulation subsystem remains the single source of truth; a capability may request actions and read state only through explicit interfaces.

A capability exposes:

- Unique identifier.
- Version.
- Dependencies.
- Configuration schema.
- Runtime interfaces.
- Input actions.
- UI contributions.
- Simulation integrations.
- Resource requirements.
- Permission requirements.
- Lifecycle hooks.

### Capability catalogue

Character capabilities:

- On-foot movement.
- Sprinting.
- Crouching.
- Crawling.
- Climbing.
- Swimming.
- Jumping.
- Stealth.
- Carrying.
- Object manipulation.

Interaction capabilities:

- Doors and locks.
- Containers.
- Search and inspection.
- Equipment usage.
- Tools.
- Switches and machinery.
- Environmental mechanisms.

Survival capabilities:

- Injury.
- Bleeding.
- Pain.
- Fatigue.
- Hydration.
- Temperature stress.
- Consciousness.
- Medical treatment.
- Death.

Combat capabilities:

- Melee.
- Firearms.
- Aiming.
- Ammunition.
- Recoil.
- Weapon handling.
- Ballistics and projectile simulation.
- Damage response.

Combat is optional; missions do not need weapons.

Vehicle capabilities:

- Driving.
- Steering.
- Acceleration.
- Braking.
- Vehicle damage.
- Fuel.
- Vehicle entry and exit.
- Passenger behaviour.
- Vehicle AI.
- Pursuit behaviour.

Technical capabilities:

- Hacking.
- Electronics.
- Power systems.
- Communications.
- Surveillance.
- Sensors.
- Data access.

Investigation capabilities:

- Evidence collection.
- Inspection.
- Clue management.
- Deduction.
- Interviews.
- Tracking.

Social capabilities:

- Dialogue.
- Negotiation.
- Reputation.
- Trust.
- Team relationships.
- NPC communication.

Advanced capabilities:

- Multiplayer.
- Cooperative interaction.
- Team roles.
- Medical specialists.
- Organization systems.
- Character progression.
- Persistent campaigns.

This is a long-term catalogue, not a first-release requirement.

## 10. Mission architecture

Every mission is an independent content package executed by the shared ZERO runtime.

A mission defines:

- Identity and metadata.
- World and environment.
- Starting conditions.
- Characters and NPCs.
- Available capabilities.
- Capability configuration.
- Objectives.
- Events.
- Triggers.
- Mission rules.
- UI configuration.
- Audio and presentation.
- Save-state requirements.
- Completion and failure conditions.

### Mission lifecycle

1. Discover package.
2. Validate package.
3. Resolve dependencies.
4. Load mission configuration.
5. Create an isolated mission context.
6. Activate required capabilities.
7. Load the world.
8. Initialize entities and NPCs.
9. Initialize objectives and event subscriptions.
10. Start simulation.
11. Save mission state as required.
12. Complete, fail or exit mission.
13. Release mission-owned resources.
14. Destroy mission context.

A mission must not leave behind global state, event subscriptions, entities or resources after unload.

### Mission isolation

Each mission has its own:

- World context.
- Entity namespace.
- Event namespace.
- Save namespace.
- Objective state.
- Configuration.
- Resource ownership.
- Capability activation list.

Missions activate only the capabilities they declare. A mission cannot modify another mission's save data or global engine settings. Mission content cannot have unrestricted access to the OS, local files or network.

## 11. Mission package format and installation

Mission packages are portable, versioned and independently installable. Use a defined format such as `.zero-mission`.

Illustrative structure:

```text
building_escape.zero-mission
├── manifest.json
├── mission.json
├── capabilities/
│   └── configuration/
├── world/
│   ├── level_data/
│   └── environment_data/
├── entities/
│   ├── characters/
│   ├── objects/
│   └── vehicles/
├── objectives/
├── events/
├── ui/
├── audio/
├── localization/
├── assets/
├── thumbnails/
└── integrity/
```

The actual format must be specified and versioned before editor and runtime implementation.

### Manifest

Contains:

- Mission ID.
- Mission name.
- Description.
- Creator ID.
- Package version.
- Minimum compatible runtime version.
- Supported platform.
- Required capabilities.
- Capability version constraints.
- Dependencies.
- Package size.
- Entry point.
- Asset references.
- Permissions.
- Content rating.
- Integrity metadata.
- Optional signature information.

### Installation workflow

1. Player opens the mission browser.
2. Player selects a mission.
3. Game retrieves package metadata.
4. Game checks compatibility.
5. Game checks required capabilities and dependencies.
6. Package downloads to a temporary staging directory.
7. Game verifies integrity and authenticity where signatures are available.
8. Package is safely extracted.
9. Mission validator checks structure and references.
10. Game commits the installation.
11. Mission appears in installed mission library.

Installation is transactional. Incomplete or invalid packages never become active installed missions.

### Package integrity and trust

Use cryptographic hashes to verify contents. Use digital signatures for official packages and, where supported, trusted distribution channels. A hash alone does not prove creator identity.

Community packages are untrusted content. They must not execute arbitrary native code, OS commands or unrestricted downloaded scripts.

Mission logic initially uses:

- Declarative configuration.
- Approved event definitions.
- Objective graphs.
- State machines.
- Behaviour graphs.
- Allowlisted actions.
- Validated references to runtime capabilities.

Advanced extensions may eventually use restricted scripting with explicit permissions, resource limits and a carefully defined API.

### Permission model

Mission API permissions are **deny-by-default**. The permission grantor is the package manager / runtime validator. Any grantable capability permission beyond the defaults requires both an explicit declaration in the manifest and user consent at install or first activation.

- Grantable-by-default basics: audio playback, haptics, localized assets, save within the mission namespace and read of packaged allowlisted assets.
- Non-grantable in the first runtime: native code, OS commands, process spawning, unrestricted filesystem access, unrestricted network, raw sockets, arbitrary `res://`/`user://` writes and user save data outside the mission namespace.
- Network access is non-grantable for the first offline runtime. Future online missions require explicit user consent and allowlisted domains.

### Trust anchor and key management

Cryptographic hashes detect corruption only; they do not prove creator identity. Expected digests come from a **signed distribution catalog or a local install record**, never solely from the package's self-reported `integrity/` folder. Official signatures use a root key embedded in the runtime (proposed algorithms: SHA-256 hashes and Ed25519 or ECDSA P-256 signatures); key rotation uses a signed key manifest. Unsigned community packages are labeled unauthenticated and receive corruption checks only.

### Extraction limits

Limits are enforced by the installer and **must not rely on package-declared size**:

- Compressed payload <= 250 MB.
- Uncompressed payload <= 750 MB.
- At most 10,000 files.
- Maximum path depth 16.
- Maximum decompression ratio 100:1.
- Reject absolute paths, `..` traversal, symlinks and hardlinks.

### Format restrictions

Script-bearing formats are denied: reject `.gd`, `.gdc`, `.gdextension`, `.so`, `.dll`, `.exe`, `.apk`, `.jar`, `.py`, `.js` execution, script-bearing `.tscn`/`.tres`, shaders used as executable content and arbitrary `res://`/`user://` references. The mission entry point must be a declarative `mission.json` objective/event graph. Packaged asset extensions are restricted to an allowlist.

### Mission identity and save namespace

Mission identity is composite and namespaced: `creatorId::missionId::majorVersion`. Install-time collision rejection is mandatory. Saves are keyed by that composite namespace. Updates preserve the save namespace; a major-version change creates a new namespace and must use an explicit migration or preserve the old save.

### Installed package verification

"Installed package verification" is a **local** integrity check. It must not require an online service for offline missions.

### Updates and removal

Mission manager supports version checks, package updates, update rollback, dependency resolution, uninstallation, orphaned asset cleanup, save compatibility checks and installed package verification. Updates must not silently destroy player progress; an update that cannot migrate safely is rejected with a structured diagnostic and the existing player progress is preserved.

## 12. ZERO Mission Studio

Mission Studio is the primary creation environment: a professional desktop editor, not merely a configuration screen.

### Main editor areas

Scene and world editor:

- 3D viewport.
- Object placement.
- Scene hierarchy.
- Environment configuration.
- Terrain and geometry tools.
- Lighting.
- Collision visualization.
- Navigation visualization.

Entity editor:

- Character placement.
- NPC configuration.
- Object configuration.
- Vehicle placement.
- Component inspection.
- Physics properties.
- Interaction definitions.

Mission editor:

- Objective graph.
- Event graph.
- Trigger configuration.
- Mission state transitions.
- Completion and failure conditions.

Capability editor:

- Browse available capabilities.
- Enable and disable capabilities.
- Configure capability settings.
- Inspect dependencies.
- Preview registered controls.
- Validate capability compatibility.

AI editor:

- Patrol routes.
- Perception settings.
- Behaviour graphs.
- Search patterns.
- Investigation rules.
- NPC objectives.

Puzzle editor:

- Mechanism placement.
- Logic connections.
- Physical constraints.
- Conditions.
- Inputs and outputs.

UI editor:

- Contextual actions.
- Mission-specific HUD.
- Control layouts.
- Interaction prompts.
- Accessibility configuration.

Testing tools:

- Play-in-editor.
- Simulation pause and step.
- Time scaling.
- Entity inspection.
- Physics inspection.
- AI perception visualization.
- Physiological state inspection.
- Event logs.
- Performance profiling.
- Mission validation.

### Shared runtime contracts

Mission Studio and the Android game must use the same schemas and definitions for mission data. The editor must not invent a separate mission format the game interprets differently.

Where practical, use the same engine simulation code for desktop previews and game execution. The editor may offer additional diagnostics, but mission behaviour remains compatible with the mobile runtime.

The Mission Studio desktop stack remains an open choice, but it **must either link the same simulation modules as the game or drive a headless ZERO runtime process**. It must not reimplement simulation. The Phase 5 stack choice must satisfy this requirement; Phase 5 work is conditional on, or neutral to, the selected stack.

### Desktop editor architecture

Separate modules for project management, asset management, scene editing, entity editing, capability configuration, objective and event editing, simulation preview, validation, packaging and publishing. Support undo/redo, autosave, project versioning, asset references, dependency inspection and migration between project versions.

## 13. Dynamic controls and UI

Controls are capability-driven. A mission does not define arbitrary low-level input handling; it requests registered actions from capabilities.

Driving capability registers steer left/right, accelerate, brake, handbrake, change camera, exit vehicle. Stealth capability registers crouch, hide, lean, quiet movement. UI decides presentation on current device.

### Control architecture

Separate:

1. Physical input.
2. Input mapping.
3. Gameplay action.
4. Capability action.
5. UI presentation.

Same gameplay action can be activated by touchscreen, keyboard, controller or future devices.

Interface supports contextual controls, expandable action groups, configurable positions and sizes, sensitivity settings, accessibility options and device-specific layouts. Controls appear only when relevant and available.

## 14. Simulation fidelity and performance

Use tiered simulation fidelity.

Tier 1 Critical simulation: high accuracy/frequent updates where outcome directly affects gameplay — player movement, active injury, nearby object interaction, immediate collision, active vehicle handling.

Tier 2 Nearby world simulation: moderate detail for nearby NPCs and objects — perception, object movement, environmental interactions, nearby mechanisms.

Tier 3 Distant simulation: reduced-rate simplified updates plus event-driven wake — distant NPC schedules, off-screen changes, unobserved activity.

Tier 4 Dormant simulation: zero continuous simulation; wakes only on explicit events — unloaded areas, inactive entities, dormant objects.

Tier 1–4 describe simulation fidelity. Tier A/B/C below describe operational degradation states; the two scales are distinct.

### Scheduler contract

- **Core runtime** owns fidelity-tier assignment and budget enforcement. Budgets and the degradation policy are enforced centrally, not by individual missions or capabilities.
- **Mission runtime** supplies mission importance through an explicit interface.
- **Presentation** supplies visibility through an explicit interface.
- **Simulation systems** expose a fidelity-tier interface so the core runtime can change their fidelity.

Tier assignment uses **relevance + distance + visibility + mission importance**, never distance alone. A distant mission-critical NPC may still need simulation.

### Performance rules

- Avoid unnecessary physics bodies.
- Use simplified collision geometry.
- Use level-of-detail systems.
- Limit expensive dynamic shadows.
- Use efficient animation update policies.
- Avoid excessive per-frame allocations.
- Use event-driven state changes where appropriate.
- Profile on actual Android hardware.
- Define CPU, memory, storage and frame-time budgets.
- Ensure asset quality and simulation complexity scale to device capability.
- Degrade gracefully on weaker hardware.

### Provisional performance budgets

These are provisional baseline targets to validate in Phase 0, not measured results. Phase 0 task 0.16 establishes the measured baseline; later device work must compare against these thresholds, not merely record numbers.

Metrics and units:

- p95 frame time (ms).
- Peak resident memory (MiB).
- Mission storage (MB compressed / MB uncompressed).
- 10-minute sustained run.
- Hitch count (>100 ms frames).
- Average core utilization (%).

Device-class pass/fail targets:

- Low-end Android: p95 frame time <= 33.3 ms, peak memory <= 1200 MiB, <= 5 hitches per 10 min.
- Mid-range Android: p95 frame time <= 16.7 ms, peak memory <= 2000 MiB, <= 2 hitches per 10 min.
- High-end Android: p95 frame time <= 16.7 ms, peak memory <= 3000 MiB, <= 1 hitch per 10 min.
- CPU average utilization <= 70% of one core on the active class; if the platform API cannot report this reliably, record that limitation and use frame-time p95 as the enforceable CPU proxy.
- Package base app storage <= 1500 MB; individual mission package <= 250 MB compressed / <= 750 MB uncompressed.

Test workload: Building Escape vertical slice with one player, at least one pursuer, four to six rooms and at least 30 active interactables; 10 minutes continuous play per device class.

### Degradation tiers

Degradation tiers are operational pass/fail states enforced by the core runtime:

- **Tier A — Full:** all enabled capability visuals and fidelity active.
- **Tier B — Reduced:** fewer dynamic shadows, reduced LOD distance and lower update rate for Tier 2 systems; Tier 1 unchanged.
- **Tier C — Critical-only:** Tier 1 active, Tier 2 reduced-rate, Tier 3 event-only, Tier 4 dormant; the objective remains completable.
- **Pass rule:** if Tier A misses budget, step down automatically to B then C. The mission must remain completable at Tier C and within budget. Failure means a crash, objective non-completion or a budget miss at Tier C.

## 15. Technical architecture principles

### 15.1 Explicit contracts

Every module exposes a documented interface. Avoid direct references between unrelated systems. Missions communicate through approved runtime interfaces, events and capability APIs.

### 15.2 Dependency inversion

High-level systems depend on stable interfaces, not implementation details. Mission system depends on a character-control interface, not a particular character controller implementation.

### 15.3 Composition over inheritance

Prefer composing entities from components and capabilities over deep class hierarchies. Characters, NPCs and vehicles are assembled from required functionality.

### 15.4 Single ownership of state

Every important state has one authoritative owner. **A capability is a stateless activation/configuration façade over simulation interfaces and never owns, duplicates or writes authoritative state; authoritative state always belongs to a simulation or runtime owner.** Other systems consume state through defined interfaces. No duplicate conflicting state. Simulation state is authoritative; presentation effects never decide gameplay outcomes.

| State / concern | Authoritative owner |
| --- | --- |
| Injury, bleeding, pain, consciousness, death, fatigue, hydration, temperature stress and medical treatment | Physiology simulation |
| Object manipulation and pushing/pulling/lifting/carrying; object mass and contacts | Physics + interaction affordance system |
| Locomotion and stealth effects | Character locomotion + perception (not capability state) |
| Driving, vehicle damage and fuel | Vehicle dynamics + physics |
| Audio propagation | Simulation (audio propagation system) |
| Audio playback | Presentation |
| Lighting and visibility | Environment simulation |
| Rendering and HUD rendering | Presentation |
| Mission UI configuration | Mission runtime |
| Mission progress and objective state | Mission runtime |
| Input mapping | Core runtime |
| Physical input detection | Platform layer |
| Package metadata | Package manager |
| Player data and progress | Player data store, separate from mission packages |

### 15.5 Event-driven communication

Use events for decoupled communication: character injured, door opened, object moved, NPC detected player, vehicle damaged, objective completed, character died. Events have schemas, ownership and lifecycle rules. Use direct calls for tightly coupled operations. Do not turn the engine into an untraceable event bus.

### 15.6 Versioned interfaces

Capabilities, mission schemas, package formats and editor APIs have explicit versions. Runtime validates compatibility and provides migration where possible. If migration is impossible, the runtime **rejects the mission load or update with a structured diagnostic**; it must never silently discard or overwrite player progress.

### 15.7 Isolation and fault containment

A failure in one mission must not corrupt another mission or global player data. A failed capability produces controlled error and clear diagnostic. Invalid packages are rejected before execution. Mission state isolated from global account and platform state.

### 15.8 Observability

Structured diagnostics for mission loading, capability activation, entity creation, physics errors, AI decisions, simulation state changes, save/load, package validation and performance bottlenecks. Mission Studio exposes useful diagnostics without requiring source inspection. Diagnostics are structured and controlled; they must not become an unrestricted mission API or expose another mission's data.

## 16. Data architecture

Separate data categories:

- **Engine data:** internal runtime definitions and system configuration.
- **Capability data:** manifests, configuration schemas, supported actions.
- **Mission data:** world setup, objectives, events, entities, configuration.
- **Player data:** settings, installed missions, local progress, preferences.
- **Character data:** identity, equipment, skills, persistent simulation state where supported.
- **Distribution metadata:** publisher identity, versions, descriptions, compatibility, release info.

Never mix player save data with mission package contents. Mission updates must not overwrite player progress.

## 17. First official mission: Building Escape

The first mission is the default offline experience, bundled with the game and playable immediately after installation. It must not require an account, internet access, mission download, server or multiplayer connection.

### Story premise

An ordinary person in everyday clothing, such as a T-shirt, combat jeans and a cap, is trapped inside a building and must survive and escape while dangerous agents search for them. The character is not initially a fully equipped soldier. Emphasize observation, decision-making, movement, stealth, environmental interaction and survival.

### Gameplay

The player can explore rooms/corridors, observe enemy behaviour, hide, crouch, move quietly, search objects, open/close doors, lock or barricade doors where possible, move furniture, find equipment, solve environmental puzzles, discover alternative routes, use objects to distract pursuers and escape through different routes. Do not force shooting. Combat, if present, is optional or limited.

### Recommended initial scope

- One building floor.
- Four to six rooms.
- One or two corridors.
- One player character.
- One or two pursuing agents.
- Two escape routes.
- Several meaningful interactable objects.
- Three to five mission objectives.
- A limited number of environmental puzzles.

### Mission progression

1. Character becomes aware of danger.
2. Player investigates immediate environment.
3. Pursuers begin searching.
4. Player discovers useful items and possible routes.
5. Player manipulates environment to create opportunities.
6. Player makes decisions about risk and movement.
7. Player reaches an escape route.
8. Mission resolves based on actions and condition.

### First-mission capabilities

- On-foot movement.
- Stealth.
- Interaction.
- Object manipulation.
- Inventory.
- Basic physiology and injury.
- NPC perception and pursuit.
- Environmental puzzles.
- Mission objectives.
- Contextual mobile controls.

Driving, multiplayer, advanced surgery, organizations and complex combat are not required.

## 18. Future mission examples

### Secret Assignment

Capabilities: on-foot movement, stealth, investigation, equipment, hacking, communication, objectives, extraction. A covert operation with multiple approaches and consequences.

### Police Pursuit

Capabilities: driving, vehicle physics, vehicle damage, navigation, AI pursuit, environmental collision, character injury, objectives. Route decisions, handling, obstacles and collision consequences.

### Rescue Operation

Capabilities: on-foot movement, team communication, medical assessment, carrying, injury, NPC behaviour, objectives. Locate and evacuate injured people under difficult conditions.

### Survival Scenario

Capabilities: physiology, inventory, environmental simulation, object manipulation, crafting if implemented, resource management, AI threats. Survive in hostile environment using available resources.

### Community Missions

Creators combine supported capabilities to produce new experiences using the same underlying systems with different objectives and presentation.

## 19. Character progression and long-term systems

May support persistent characters, skills/experience, equipment progression, specialization, medical history, relationships, team membership, assignments, reputation and mission consequences. All progression is optional and mode-dependent. Creators choose fresh, persistent or mission-specific characters. Do not force one progression system.

## 20. Multiplayer and organizations

Multiplayer is a future expansion, not a first-release requirement. Avoid assumptions that make it impossible later.

Potential future systems: cooperative/competitive missions, teams, organizations, roles/specialists, shared objectives, medical support, betrayal/conflicting objectives, persistent assignments, organization management and separate web dashboard for owners.

These require identity, authorization, server authority, persistence, synchronization, anti-cheat and moderation. Design as separate services and capabilities when ready. Do not build organization backend before offline game and mission ecosystem are proven.

## 21. Security, moderation and content governance

Community mission support creates significant security and operational responsibility.

Required protections:

- Package validation.
- Content hashing.
- Publisher signatures where applicable.
- Dependency validation.
- Safe extraction.
- File path traversal protection.
- Package size limits.
- Resource limits.
- Mission API permissions.
- No unrestricted native code execution.
- Save isolation.
- Content reporting.
- Creator attribution.
- Version rollback.
- Compatibility checks.

Mission API permissions are deny-by-default; the grantor, non-grantable list, trust anchor, extraction limits and format denylist are specified in §11. Define rules for copyrighted assets, offensive content, user-generated media and prohibited content. Treat community missions as untrusted input even from official distribution.

## 22. Testing and quality assurance

Engine tests: physics correctness, character state transitions, injury calculations, event lifecycle, resource cleanup, save/load integrity, capability activation/shutdown.

Mission tests: package validation, dependency resolution, objective progression, completion, failure, save compatibility, unload/reload.

Editor tests: project serialization, undo/redo, asset references, mission export, schema validation, runtime compatibility.

Visual tests: character proportions, animation quality, lighting, object interactions, collision alignment, mobile UI, performance/readability.

Device tests: low-end/mid-range/high-end Android, different screen sizes/aspect ratios, memory-constrained devices, offline operation, interrupted installation and interrupted updates.

## 23. Recommended implementation technology

Initial project:

- Godot 4.x for game runtime.
- GDScript for core gameplay and integration.
- Blender for 3D asset creation and procedural asset generation.
- Blender Python API for automated asset pipelines.
- MPFB2 as possible human-character base-mesh workflow.
- Git for source control.
- Android SDK and ADB for Android builds and testing.
- Desktop application built around shared mission schemas and ZERO runtime.

The tools above are recommended options, not a fixed dependency set. In particular, Blender is optional and listing it here does not make it a project dependency; see §23.1.

Godot is reasonable for Android-first, but engine and renderer must be pinned to a tested stable release. Use Godot 4.x stable and pin the exact version before one-time setup; export templates, JDK, NDK and CMake versions follow that pinned release. The Compatibility renderer is the initial candidate/default to validate, not an unconditional final pin; the final renderer and engine version are pinned only after device validation. Validate the development laptop and actual Android devices; renderer choice on one does not prove the other.

Mission Studio technology is selected according to required editor experience. Godot-based editor or separate desktop application can work, provided the same mission contracts and runtime definitions are used. **Do not create two independent simulation engines.** No desktop technology is pinned by this architecture.

### 23.1 Toolchain and delivery constraints

The toolchain described in §23 is future/reference only. The operational constraints for this phase are:

- No installs or downloads are performed here.
- Git is initialized with an SSH `origin`; commits are authorized when requested. Pushing is not authorized.
- No builds, exports or device execution are performed here.
- Blender is optional, not a project dependency. When used, it is available at `/home/muhammad/.local/share/blender-app/blender`, version 5.3.0, and is not on PATH, so it must be invoked by absolute path. Equivalent open-source modelling tools may be used instead.
- MPFB2 is optional and its compatibility with Blender 5.3.0 is unverified. No add-on installation is required; procedural workflows and suitable existing assets are the alternative.
- No Google Play developer account is required. Delivery is a signed native Android APK installed directly with `adb`; AAB generation and Play Store submission are out of scope.
- Local saves and installed mission data stay on the device; offline play must not require a distribution account or service.

## 24. Development roadmap

### Phase 0 — Technical feasibility

Prove hardware/toolchain can produce required assets and runtime experience: install and validate Godot, validate Blender automation, generate basic human character, rig and animate, create small realistic environment, import into Godot, test movement and interaction, test Android export, measure performance.

### Phase 1 — Core runtime

Implement game lifecycle, character entity, locomotion, camera, interaction, physics, basic animation, save system and input abstraction.

### Phase 2 — First simulation systems

Implement object manipulation, inventory, NPC perception, basic AI, injury/physiology foundations, environmental puzzles and contextual controls.

### Phase 3 — Mission framework

Implement mission manifest, mission loader, capability registry, objective manager, event system, mission lifecycle, mission isolation and package validation. First official mission uses this framework rather than bypassing it.

### Phase 4 — First offline mission

Complete Building Escape: playable, polished, stable and bundled with Android game.

### Phase 5 — Mission Studio

Build project management, scene editor, entity placement, capability configuration, objective graph, AI configuration, mission preview, validation and package export. The desktop stack is chosen here subject to the sharing mechanism in §12: link the same simulation modules as the game or drive a headless ZERO runtime process, with no reimplementation.

### Phase 6 — Mission installation

Implement installed mission library, package installation, integrity checks, dependency management, updates, uninstallation and offline execution.

### Phase 7 — Community ecosystem

Implement creator publishing, discovery, moderation, ratings, reviews and distribution.

### Phase 8 — Advanced capabilities

Introduce additional systems as independent modules: driving, advanced combat, medical simulation, investigation, multiplayer, organizations and persistent campaigns.

## 25. Final architectural rules

Non-negotiable project constraints. The vision lists twenty numbered final rules; rules 21–25 below restate its five strongly enforced architectural decisions as rules so that all non-negotiable constraints appear in one numbered list. Both groups are binding.

1. The core runtime must not depend on a specific mission.
2. Missions must not contain copies of core gameplay systems.
3. Capabilities must be reusable across multiple missions.
4. Mission content must use versioned schemas.
5. Mission logic must execute through controlled runtime interfaces.
6. Community packages must never receive unrestricted native code execution.
7. Mission state must be isolated.
8. Player data must be separate from mission package data.
9. Each subsystem must have a clear owner for its state.
10. Cross-system communication must use explicit interfaces or well-defined events.
11. The editor and game must share the same mission contracts.
12. Simulation fidelity must be configurable and performance-aware.
13. Important gameplay outcomes must be determined by simulation state, not presentation effects.
14. Offline gameplay must not depend on distribution services.
15. The first mission must be built using the same mission framework intended for community missions.
16. Multiplayer and other future systems must not compromise the offline foundation.
17. Every subsystem must be testable independently.
18. Every major architectural decision must be documented.
19. Breaking schema and API changes must have migration strategies.
20. No subsystem should be implemented merely because it might be useful someday. Implement it when there is a concrete requirement and a defined contract.
21. **Never confuse a capability with a mission.** Driving is a capability; police pursuit is a mission. Same driving capability reusable in racing, escape, transport or community missions.
22. **Never allow mission packages to become independent applications.** Packages contain content, configuration, objectives, event graphs and references to approved capabilities, not unrestricted executable code. Essential for security, compatibility and maintenance.
23. **The simulation must own the truth.** Visual layer never decides injury/unconscious/dead. Physiology owns those states. Physics owns physical outcomes. Mission interprets outcomes for objectives.
24. **Build desktop editor and Android runtime around the same contracts.** Shared schemas, capability definitions, asset conventions and simulation interfaces are essential.
25. **Build the first mission as the reference implementation.** Building Escape demonstrates architecture, not bypasses it. If a feature cannot be expressed through the intended framework, examine the framework.

## Product summary

ZERO is a simulation-driven game platform in which the engine provides reusable systems for human behaviour, physical interaction, environmental simulation, AI, injury, survival and mission execution.

The Android game provides player experience and offline runtime. Mission Studio provides dedicated desktop construction/testing. The ecosystem allows official and community creators to distribute independent installable experiences.

First built-in mission is an offline building-escape scenario demonstrating core character, stealth, interaction, physics, AI and survival systems.

Long-term ambition is not merely more levels; it is a platform where new experiences are built from reusable simulation capabilities without a new game engine for every mission.

## Five architectural decisions to enforce strongly

These are the same constraints as rules 21–25 above, stated in the form used by the vision:

1. **Never confuse a capability with a mission.** Driving is a capability; police pursuit is a mission. Same driving capability reusable in racing, escape, transport or community missions.
2. **Never allow mission packages to become independent applications.** Packages contain content, configuration, objectives, event graphs and references to approved capabilities, not unrestricted executable code. Essential for security, compatibility and maintenance.
3. **The simulation must own the truth.** Visual layer never decides injury/unconscious/dead. Physiology owns those states. Physics owns physical outcomes. Mission interprets outcomes for objectives.
4. **Build desktop editor and Android runtime around the same contracts.** Shared schemas, capability definitions, asset conventions and simulation interfaces are essential.
5. **Build the first mission as the reference implementation.** Building Escape demonstrates architecture, not bypasses it. If a feature cannot be expressed through the intended framework, examine the framework.

## One important distinction about realism

Position ZERO as a **believable real-world simulation**, not a claim that every subsystem is scientifically complete.

Physiology models blood loss, injury severity, consciousness and treatment consequences at a gameplay-appropriate level; not a complete human physiological model. Physics makes weight, friction, momentum and manipulation meaningful without molecular simulation. Goal: consequences are consistent, understandable and believable.

## What to build first

First development milestone: **playable Building Escape vertical slice**.

It demonstrates:

- One convincing human character.
- Walking, running, crouching and hiding.
- Natural object interaction.
- Doors, furniture and movable objects.
- Meaningful weight and collision.
- One or two intelligent pursuers.
- Basic injury and physiological consequences.
- Environmental puzzles.
- Two escape routes.
- Dynamic touchscreen controls.
- Offline mission execution.
- Mission loading through the same framework intended for community content.

After that works, build Mission Studio around systems proven in runtime.

Strongest recommendation: make **simulation runtime and mission architecture the foundation**, not the editor. The editor exposes that foundation to creators; runtime makes experiences possible. This is the distinction between a game with a level editor and a genuine mission-driven platform.
