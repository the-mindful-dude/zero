# ZERO — Platform Vision and Technical Architecture

Document type: Architecture specification — vision, contracts and constraints. It is not a record of implementation status.
Scope: product definition, simulation design, mission platform, creator tooling, content format, toolchain reference and roadmap.

Companion specifications: [`MISSION_SPECIFICATION.md`](MISSION_SPECIFICATION.md) defines the normative mission-facing contracts (avatar binding, lifecycle, camera profiles, execution modes, `.zero-mission` package format); [`CAPABILITY_API.md`](CAPABILITY_API.md) defines the capability contract. This document is the architecture and design reference; it points to those specifications for normative detail rather than duplicating their schemas. Code examples and illustrative structures in this document are not validated schemas and do not imply current support.

ZERO is not a conventional 3D game with a collection of missions. It is **a modular, simulation-driven mission platform built on an existing engine** — Godot 4.7.2 stable — not a new game engine.

**Strategic commitment:** ZERO owns the runtime, simulation systems, capability standards, mission package specification, creator SDK and a focused Godot editor extension. It does not own every tool creators use to produce content: it is not another Blender, Unity or Godot. Competitive value is the number of different experiences creators can compose from the same player character, physics, simulation and capability systems.

The game provides the underlying world simulation, character systems, physics, artificial intelligence, interaction framework and rendering. Missions use those systems to create different experiences. The v1 authoring environment is a ZERO Creator Plugin inside the Godot editor. Players install mission packages into the mobile game and play them.

Two active products and one v1 authoring environment:

1. **ZERO Game:** The Android game and its runtime.
2. **ZERO Creator Plugin:** the v1 authoring environment — a Godot `EditorPlugin` (GDScript, authoring-time only) for building, testing, validating and exporting missions, not a separate product. A separate standalone Mission Studio is deferred pending proven creator need.
3. **ZERO Mission Ecosystem:** Optional distribution for official and community-created missions; never required for offline play.

Core principle:

**A mission should define an experience, not implement its own game engine.**

A creator should be able to make a building escape, a covert assignment, a police pursuit, a survival scenario or a complex rescue simulation without rebuilding character movement, physics, health, animation, controls, inventory or AI from scratch.

Qualification: no architecture can be perfectly future-proof. The objective is strict boundaries, stable interfaces, replaceable subsystems, versioned contracts and measurable performance limits so the platform can evolve without repeatedly rewriting its foundation. Scalability, isolation and the rule that **simulation owns the truth** are primary design constraints, not later optimizations.

## 1. Product definition

ZERO is a modular, mission-driven 3D simulation and action platform focused on believable human behaviour, physical interactions, environmental systems, survival, decision-making and player-created experiences. The Godot 4.7.2 stable runtime hosts all five logical layers described in §3; GDScript is the initial language for engine systems and capability integration.

Unlike a conventional game where the developer determines every available experience, ZERO is designed around an extensible mission framework.

Three concepts stay independent:

- **The character:** the player's persistent identity, appearance, selected body model, equipment, progression and applicable attributes. It belongs to the player, not to a mission.
- **The capabilities:** reusable actions and simulation systems the runtime makes available (walking, jumping, driving, climbing, hiding, object interaction, and so on).
- **The mission:** environment, situation, rules, objectives, events, restrictions and capability combinations that create one experience.

A player selects one character and uses it in Building Escape, a secret assignment and a racing mission alike. Creators never substitute their own avatar; they decide spawn, equipment, objectives and permitted actions. See [`MISSION_SPECIFICATION.md`](MISSION_SPECIFICATION.md) §2 and §4 of this document.

The official game provides a core runtime and a collection of reusable simulation capabilities. Official developers and community creators use those capabilities to construct independent missions with different environments, objectives, mechanics, rules, interfaces and gameplay experiences.

A mission can be a stealth escape, a secret assignment, a police pursuit, a rescue operation, a survival scenario, an investigation, a technical operation or something entirely different.

The game must not force every mission into one genre or control scheme.

### Product principles

- Simulation before arbitrary game abstractions.
- Reusable systems instead of mission-specific implementations.
- Modular capabilities instead of a monolithic gameplay controller.
- Believable consequences instead of conventional health bars and life counters.
- Player freedom within clearly defined physical and mission rules.
- A persistent, player-owned character shared across missions.
- Offline play as a first-class feature.
- Community-created content as a fundamental part of the platform.
- Strong separation between the game runtime, mission content and creator tools.
- Performance and scalability designed into the architecture rather than added later.

## 2. Two active products and one v1 authoring environment

### 2.1 ZERO Game

The game is the player-facing application, initially targeting Android and built on Godot 4.7.2 stable.

It provides:

- The 3D rendering environment.
- Character and NPC simulation, including the player-owned avatar resolved through an avatar provider.
- Physics and collision.
- Human movement and interaction.
- Environmental simulation.
- Artificial intelligence.
- Inventory and equipment.
- Medical and physiological simulation.
- Mission execution, capability activation and execution-mode authority.
- Dynamic controls and interfaces.
- Local saves and mission progress.
- Mission installation and management.

The game must operate offline for built-in missions and for community missions already installed and not requiring online services.

### 2.2 ZERO Creator Plugin (authoring environment)

Mission authoring happens in a **ZERO Creator Plugin**: a Godot `EditorPlugin` written in GDScript that adds a `ZERO CREATOR` section to the existing Godot editor. It is an authoring-time front end over the same contracts the Android runtime uses; it is not a separate product, not a sixth layer and not a second simulation engine. It does not become a standalone desktop application in v1.

The plugin reuses Godot's 3D viewport, scene hierarchy, inspector, animation tools, asset importing, physics inspection and play-in-editor testing environment. A custom 3D editor is not built. React, Electron and Tauri are not introduced in v1.

Its sections cover Mission Configuration, Player Configuration, Capabilities, Camera and Views, Objectives, Event Graph, AI Configuration, Physics Configuration, UI and Controls, Multiplayer Configuration, Mission Testing, Validation and Export Mission. Through them a creator can:

- Assemble environments and place characters, NPCs, objects, vehicles and environmental elements.
- Configure physics properties, interactions, events, triggers, conditions and puzzles.
- Select and configure capabilities, AI behaviour and mission-specific UI.
- Preview and test missions using the shared runtime, run validation and performance checks, and export installable `.zero-mission` packages.

A creator does not need to write code to build an ordinary mission. Advanced creators may eventually receive an approved SDK/extension path or visual-logic tooling, but the basic workflow is accessible through editor tools.

The plugin must use the same schemas and definitions as the game; it must not invent a separate mission format or reimplement simulation. Where practical, play-in-editor uses the same simulation code as the Android runtime; the editor may add diagnostics only. Plugin GDScript is **authoring-time only** and is never packaged or executed as mission content.

Godot is the **first supported authoring environment, not a requirement of the mission package format**. Later tools (Blender export plugin, Unity/Unreal mission exporters, a CLI packaging tool) may export into the same format; supporting a platform does not mean accepting an arbitrary game from that platform as a mission. glTF 2.0 / GLB is the canonical interchange for scene structures, meshes, materials, animations and skins.

A separate standalone Mission Studio — for mission browsing, publishing, project management or simpler workflows if creators prove a need — is **deferred**, never a v1 dependency. See §24 for its position in the authoritative development order.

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

The distribution service must not be required for offline gameplay. The game must be able to launch an already-installed mission without contacting a server. Execution modes and authority are covered in §20.

## 3. Runtime architecture — five logical layers

The architecture is divided into five **logical ownership boundaries inside one runtime**, not five separately running applications. A single Godot process may contain all five; they may be split by execution mode later without changing their contracts. The ZERO Creator Plugin is an authoring-time front end over these contracts, never a sixth layer.

| # | Logical layer | Owns | Does not own |
| --- | --- | --- | --- |
| L1 | **Player and Avatar** | Player profile, selected character, appearance, progression, equipment, applicable attributes and persistent character data | Mission world state, simulation outcomes, mission progress |
| L2 | **Simulation** | Authoritative physics, physiology, locomotion, AI, environment, object behaviour, vehicle dynamics, perception, damage/injury, medical computation and mechanisms | Mission objectives, capability lifecycle, presentation state |
| L3 | **Capability** | Stateless activation/configuration façades and their declared contracts | Authoritative state, budget decisions, mission identity |
| L4 | **Mission Runtime** | Loading, configuration, world setup, objectives, event graphs, mission rules, mission UI configuration, mission save state, cleanup and declared capability activation | Global engine state, player identity, another mission's data |
| L5 | **Presentation and Platform** | Camera profiles, rendering, animation playback, lighting, HUD rendering, contextual prompts, audio playback, accessibility, touch controls; Android lifecycle, physical input detection and mapping, file access, audio devices, display configuration, local storage facility, network connectivity, permissions, device performance, engine diagnostics, host execution facilities and the central fidelity/budget scheduler | Authoritative simulation truth, mission objectives, player identity |

### 3.1 Responsibility mapping: former six layers → five adopted layers

Every responsibility of the former Platform, Core runtime, Simulation, Gameplay capability, Mission runtime and Presentation layers is assigned below. The invariant rows preserve the constraints attached to those layers; no former responsibility is dropped. Where a responsibility legitimately has more than one destination, both destinations and the dividing rule are stated.

#### Former Platform layer

| ID | Former responsibility | Destination | Boundary / dividing rule |
| --- | --- | --- | --- |
| P1 | Android lifecycle | L5 | Host/application lifecycle. Mission phase lifecycle remains L4 (C12). |
| P2 | Input device detection | L5 | Platform edge, exposed to L5 input mapping (C5) through an explicit interface. |
| P3 | Touch input | L5 | Same as P2; touch controls (V10) also live in L5. |
| P4 | File access | L5 | Platform facility only; no direct file access from L1–L4. |
| P5 | Audio devices | L5 | Device/playback edge; audio propagation remains L2 (S8). |
| P6 | Display configuration | L5 | Platform edge consumed by rendering (V4). |
| P7 | Local storage | L5 | Storage facility. Mission save content is owned by L4 (M10), player/character data by L1. |
| P8 | Network connectivity | L5 | Connectivity at the platform edge. Authority semantics cross the L2/L5 boundary through `SimulationAuthority` (§20). |
| P9 | Permissions | L5 | Platform permission surface; grant policy remains the package manager / runtime validator (§11). |
| P10 | Device performance information | L5 | Feeds the central fidelity/budget facility (§14); never a mission-owned budget knob. |
| P11 | Platform code must not leak into mission logic or simulation systems | Preserved across L1–L4 | Enforced by the dependency rules in §3.2. |

#### Former Core runtime layer

| ID | Former responsibility | Destination | Boundary / dividing rule |
| --- | --- | --- | --- |
| C1 | Game lifecycle | L5 (host lifecycle) + L4 (mission phase lifecycle) | One owner per phase: engine boot/host in L5, mission lifecycle in L4. No duplicated controller. |
| C2 | Scene and world loading | L4 | Mission world/entry-point loading; raw file/asset access supplied by L5 (P4/P7). |
| C3 | Entity management | L2 (authoritative simulation entities) + L4 (mission-scoped creation, namespace and teardown) | Simulation owns entity state; the mission owns the entity namespace and releases its entities on unload. |
| C4 | Component registration | L2 | Godot Nodes, Resources and scene composition are the mechanism; no custom ECS or DI framework without evidence. |
| C5 | Input mapping | L5 | Physical detection → mapping → gameplay/capability action is one chain; capabilities declare input actions in L3 (§9). |
| C6 | Event dispatching | L4 (mission events/event graphs) + L2 (simulation-internal events) | One authoritative event mechanism, no competing buses. |
| C7 | Time | L5 (host clock/time source) | Simulation consumes time through L2 interfaces; mission does not own time. |
| C8 | Simulation scheduling | L5 | Central fidelity-tier assignment and budget enforcement at the engine-host edge (D-002.1, §14). |
| C9 | Resource management | L4 (mission-owned) + L5 (platform/asset) + L2 (authoritative simulation state) | Ownership follows the state owner; unload releases mission-owned resources. |
| C10 | Save/load coordination | L4 (mission save) + L1 (player profile/character data); L5 provides storage | Preserves save isolation. |
| C11 | Capability registration | L3 | The capability layer owns the registry and contract; L4 activates declared capabilities. |
| C12 | Mission lifecycle | L4 | Unchanged responsibility, now explicitly inside Mission Runtime. |
| C13 | Runtime diagnostics | L5 (engine/host) + L4 (structured mission-scoped) | One controlled diagnostic contract; never an unrestricted mission API. |
| C14 | Load/coordinate capabilities without knowing their internal implementation | Preserved at the L4→L3 boundary | Restated in §3.2. |

#### Former Simulation layer

| ID | Former responsibility | Destination | Boundary / dividing rule |
| --- | --- | --- | --- |
| S1 | Physics | L2 | Authoritative physical outcome. |
| S2 | Locomotion | L2 | Authoritative movement state; traversal façades in L3 are actions only. |
| S3 | Physiology | L2 | Owns injury, bleeding, pain, consciousness, death, fatigue/hydration/temperature. |
| S4 | Object manipulation | L2 | Physics + interaction affordance system owns the outcome; the interaction façade is L3 (G12). |
| S5 | Environmental conditions | L2 | Includes lighting/visibility as simulation input; rendering/HUD remains L5. |
| S6 | Vehicle dynamics | L2 | Owns vehicle state, damage and fuel. |
| S7 | Perception/detection | L2 | Independent of mission objectives; NPC awareness is simulation state. |
| S8 | Audio propagation | L2 | Audio playback is L5. |
| S9 | AI decision-making | L2 | Mission supplies objectives/constraints, never AI internals. |
| S10 | Damage/injury | L2 | Physiology/physics own the consequence; presentation only reflects it. |
| S11 | Medical treatment | L2 (computation and state) | The L3 medical capability is the activation/UI façade over this owner. |
| S12 | Mechanisms (puzzles/mechanisms) | L2 | Mechanism behaviour is simulation; objective interpretation is L4. |
| S13 | Independence from mission objectives; authoritative state; mission defines objective, simulation determines outcome | Preserved in L2 | Rule 23. |

#### Former Gameplay capability layer

| ID | Former responsibility | Destination | Boundary / dividing rule |
| --- | --- | --- | --- |
| G1 | Movement | L3 | Stateless façade over L2 locomotion. |
| G2 | Stealth | L3 | Façade over L2 locomotion/perception; no stealth state in L3. |
| G3 | Combat | L3 | Optional; missions need not include weapons. |
| G4 | Driving | L3 | Façade over L2 vehicle dynamics/physics. |
| G5 | Climbing | L3 | Façade over L2 locomotion. |
| G6 | Swimming | L3 | Façade over L2 locomotion/environment. |
| G7 | Hacking | L3 | Only with a concrete requirement and defined contract (rule 20). |
| G8 | Medical treatment | L3 | Façade over L2 physiology (S11). |
| G9 | Investigation | L3 | Façade over L2 perception/interaction. |
| G10 | Equipment | L3 | Façade; persistent character equipment belongs to L1, mission inventory policy to L4. |
| G11 | Communication | L3 | Façade; network transport is L5, authority is §20. |
| G12 | Object manipulation | L3 | Façade over L2 physics + affordances (S4). |
| G13 | Stable interface | L3 contract | Expanded to the 11-field contract in §9. |
| G14 | Explicit dependencies | L3 contract | Declared and validated before activation. |
| G15 | Lifecycle management | L3 contract | Activation/shutdown declared; no state retained between missions. |
| G16 | Configuration schema | L3 contract | Versioned schema (rule 4). |
| G17 | Resource limits | L3 contract | Declared budget; never self-assigned degradation policy. |
| G18 | Stateless façade; never owns, duplicates or writes authoritative state | Preserved in L3 | Save/Network interface fields do not grant state ownership (§9). |

#### Former Mission runtime layer

| ID | Former responsibility | Destination | Boundary / dividing rule |
| --- | --- | --- | --- |
| M1 | Mission initialization | L4 | Unchanged. |
| M2 | Capability activation | L4 | Activates only declared capabilities via the L3 contract. |
| M3 | Configuration | L4 | Mission configuration, including avatar binding and camera profile selection; values remain declarative. |
| M4 | World setup | L4 | Uses L5 loading facilities; world content is mission data. |
| M5 | Objective tracking | L4 | Mission interprets simulation outcomes. |
| M6 | Mission events | L4 | Event graphs/state graphs are declarative mission logic. |
| M7 | Mission UI | L4 (configuration) + L5 (HUD/prompt rendering) | Explicit split retained. |
| M8 | Completion | L4 | Objective outcome only, determined from authoritative state. |
| M9 | Failure | L4 | Same as M8. |
| M10 | Mission save state | L4 | Namespaced by `creatorId::missionId::majorVersion`; never mixed with L1 player data. |
| M11 | Cleanup/unloading | L4 | Releases mission-owned resources, subscriptions, entities, network identities and capability activations, and reverts mission-scoped avatar changes (D-002.3). |
| M12 | No global engine state ownership/modification; no leftover state, subscriptions, entities or resources on unload | Preserved in L4 | Rules 7, 15, 22. |

#### Former Presentation layer

| ID | Former responsibility | Destination | Boundary / dividing rule |
| --- | --- | --- | --- |
| V1 | Character animation | L5 | Driven by L2 authoritative state; presentation never writes back. |
| V2 | Camera | L5 | Now camera profiles selected by L4 configuration; a camera change never creates a new gameplay system. |
| V3 | Lighting | L5 (rendering) | Lighting/visibility *state* remains L2. |
| V4 | Rendering | L5 | Unchanged. |
| V5 | HUD | L5 | HUD *configuration* remains L4 (M7). |
| V6 | Contextual prompts | L5 | Rendered from affordances declared in L2 and actions declared in L3. |
| V7 | Audio | L5 (playback) | Propagation remains L2 (S8). |
| V8 | Visual injury indicators | L5 | Reflects L2 physiology/damage; never determines it. |
| V9 | Accessibility | L5 | Presentation setting; never a gameplay rule. |
| V10 | Touch controls | L5 | Physical detection and mapping also in L5 (P3/C5); capability actions remain L3. |
| V11 | Consumes simulation state, never source of truth; visual injury reflects physiology/damage | Preserved in L5 | Rules 13 and 23. |

**Completeness check:** P1–P11, C1–C14, S1–S13, G1–G18, M1–M12 and V1–V11 are all assigned. Only Platform and Core runtime cease to be separate layers; their responsibilities are distributed, not deleted. New responsibilities introduced by the adopted vision — L1 avatar/profile and rig contract, `SimulationAuthority` execution modes, capability Events/Save/Network fields, the `.zero-mission` ZIP layout and Godot 4.7.2 authoring — are specified in §4, §9, §11 and §20 and in the companion specifications.

### 3.2 Dependency direction

Allowed edges: L4→L3 (activate/configure declared capabilities, no internals), L4→L2 (mission importance, read state, request actions), L4→L1 (request active avatar; no identity writes), L3→L2 (activate/configure façades, read state, request actions; no state writes), L2→L1 (read L1 attributes at instantiation through an explicit interface; no persistent writes), L5→L4 (host launches/unloads missions, supplies validated permissions, storage, importance and visibility), L5→L2 (consume state for rendering/audio/HUD; supply `LocalAuthority`/`NetworkAuthority` behind the L2-facing abstraction), L5→L1 (persist player data only through L1-owned contracts).

Forbidden edges: upward or cyclic edges into L1/L2/L3 internals; any mission package → OS, native code, unrestricted files, network, another mission's state or global engine state; L3 or L5 presentation → authoritative state writes; L4 → budget or degradation policy; two competing event buses, registries, save formats or diagnostic formats for the same concept.

## 4. Character simulation, avatar and humanoid rig

The character is a simulated human entity, not simply a model that can move, shoot and receive damage. It is also the player's persistent identity, owned by the player rather than by any mission.

### 4.0 Avatar and Character Profile System (L1)

The ZERO Avatar and Character Profile System is a formal engine-level system. A profile exists independently of missions and owns player identity, appearance, selected body model, equipment, progression, applicable attributes and persistent character data. Only L1 writes persistent profile data.

The mission runtime requests the active avatar through an explicit provider:

```gdscript
var player_character = avatar_provider.get_active_avatar()
```

A mission binds the active avatar with `avatar_binding: active_profile` and must not load, define or substitute its own player character definition. **A mission never replaces player identity.**

A mission MAY define starting location, outfit restrictions, equipment and weapon availability, inventory restrictions, character movement restrictions and temporary mission conditions. It MUST NOT silently replace the selected character. Female and male models may differ in body shape, proportions, clothing and appearance while sharing the same gameplay animation interfaces.

Mission-applied outfit, equipment and temporary conditions are **mission-scoped policies** (D-002.3): they apply only inside that mission context and are **reverted on mission unload**. A mission never silently persists identity or character changes; unload must leave the profile intact so a second mission can use the same character. In online execution each participant brings their own permitted avatar; missions control roles and permitted actions, not identity. See [`MISSION_SPECIFICATION.md`](MISSION_SPECIFICATION.md) §2 for the binding contract.

### 4.0.1 Humanoid Rig Contract

Every supported player avatar must satisfy the engine-level Humanoid Rig Contract. It defines required skeleton structure, bone naming conventions, root and character orientation, animation retargeting rules, standard locomotion animations, interaction animation requirements, equipment attachment points and physics/collision conventions. L1 supplies a compatible selected body, L2 consumes its physics/collision/animation interfaces and L5 performs retargeting and rendering. The contract prevents per-mission character animation and allows perspective changes without an identity change.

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

Mission configuration determines **mission-level** consequences — mission failure, checkpoint restart, mission-scoped loss, recovery by another character in online execution — interpreted from authoritative physiological state. Persistent character or campaign consequences, if any, are written only by L1 (the player-owned profile), never silently by a mission. Never arbitrarily revive a dead character unless the mission explicitly defines a fictional mechanic permitting it.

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

Puzzles should not be disconnected minigames. A player may move a heavy object to reach a high switch; the object has real mass, collision and friction. The ZERO Creator Plugin offers puzzle templates and a general-purpose mechanism system at authoring time.

**Content safety:** chemistry and science puzzles use abstract, fictionalized reactions and conditions only. No real explosive formulations, precursor lists or construction instructions may appear in mission content, documentation examples or capability configuration. For a chemical-bomb premise, implement an abstract reaction puzzle; see [`MISSION_SPECIFICATION.md`](MISSION_SPECIFICATION.md) §9 and [`CAPABILITY_API.md`](CAPABILITY_API.md) §3.

## 8. AI and NPC behaviour

NPCs have perception, internal state, goals and decision-making.

### 8.1 Perception

NPCs may detect visual movement, noise, light changes, open doors, missing objects, evidence, other characters and environmental disturbances. Detection depends on visibility, distance, obstructions, sound level and NPC state.

### 8.2 Behaviour

NPCs can patrol, investigate, search, follow, chase, hide, flee, guard, communicate, coordinate, respond to injuries, call for assistance and react to environmental changes.

### 8.3 AI architecture

Separate perception, memory, decision-making, navigation, action execution and social/communication behaviour. Creators configure reusable behaviour templates and visual tools. No completely custom AI implementation per mission.

## 9. Capability system

Capabilities are reusable gameplay modules missions request. **A capability is a stateless activation/configuration façade over simulation interfaces: it activates, configures and exposes actions and UI, but never owns, duplicates or writes authoritative state.** The owning simulation subsystem remains the single source of truth; a capability may request actions and read state only through explicit interfaces. A capability is an independently maintained subsystem exposing supported actions and behaviours, not merely a button: a driving capability covers the vehicle controller, physics integration, vehicle state, inputs, appropriate animations and emitted events, and a mission activates/configures it without implementing driving. Combat is optional; no mission is forced into a combat or control scheme.

Every capability defines the following 11-field common contract. Normative field semantics belong to [`CAPABILITY_API.md`](CAPABILITY_API.md) §2; the table is the architecture-level summary.

| Field | Purpose |
| --- | --- |
| Capability ID | Unique identity |
| Version | Compatibility |
| Dependencies | Other required capabilities |
| Configuration schema | Valid settings |
| Actions | Supported player/NPC actions |
| Events | Events it emits or consumes |
| Lifecycle | Activation and shutdown |
| Save interface | Persistent state |
| Network interface | Replication and authority rules |
| Resource budget | Expected performance cost |
| Permissions | Access to approved runtime facilities |

The three predecessor declarations from the earlier contract are **retained as explicitly named sub-declarations**, not dropped and not promoted to new top-level fields:

| Predecessor declaration | Retained as |
| --- | --- |
| Runtime interfaces | Sub-declaration under **Actions / Events**: the explicit runtime surface through which declared actions and events cross layers |
| UI contributions | Sub-declaration under **Actions**: input actions and HUD/prompt contributions owned through the runtime |
| Simulation integrations | Sub-declaration under **Dependencies**: declared simulation systems the façade reads or requests through explicit interfaces |

`Save interface` and `Network interface` are **declarative descriptors** of how the authoritative owner persists or replicates state; they do not make a capability a state owner or grant authority. Authoritative state stays with its owner: identity → L1 Avatar Profile; injury/blood loss → L2 Physiology; movement → L2 Character Movement; object mass → L2 Physics; mission progress → L4 Mission Runtime; network ownership → `SimulationAuthority` (§20). The runtime registers and coordinates capabilities without embedding their internals, resolves dependencies before activation and reports a controlled diagnostic on failure.

### Capability catalogue — long-term candidates, not v1 capabilities

The families below are a long-term catalogue. **Most are future modules; only the capabilities required for Building Escape are in the first release.** Every other family becomes a capability only when it has a concrete requirement, a defined contract, compatibility checks and validation (rule 20). Use Godot Nodes, Resources and scene composition; do not invent a custom ECS or dependency-injection framework without evidence.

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

Simulation/science capabilities (future):

- Physics: mass, weight, force, friction, torque, pressure, momentum, collision and mechanisms.
- Chemistry simulation: substances, compatibility, reactions, temperature, concentration and conditions — abstract fictionalized puzzles only (§7).
- Electrical systems: circuits, switches, voltage, current, supplies and faults.
- Human physiology: injury, bleeding, pain, fatigue, consciousness, treatment and death.

Vehicle and scenario capabilities (future):

- Racing: laps, checkpoints, timers, positions, AI and finish.
- Pursuit: awareness, pursuit logic, evasion, roadblocks and escape.

Advanced capabilities (future):

- Multiplayer as an execution mode (§20), cooperative interaction and team roles.
- Medical specialists, organization systems, character progression and persistent campaigns.

This is a long-term catalogue, not a first-release requirement. Other families named in [`CAPABILITY_API.md`](CAPABILITY_API.md) §3 — Traversal, Ranged, Survival, Social, Environment and Communication — are likewise candidates, not commitments.

## 10. Mission architecture

Every mission is an independent content package executed by the shared ZERO runtime. [`MISSION_SPECIFICATION.md`](MISSION_SPECIFICATION.md) is the normative mission-facing specification; this section states the architecture-level contract.

A mission defines:

- Identity and metadata.
- World and environment.
- Starting conditions, spawns, NPC placement and configuration.
- Player binding through `avatar_binding: active_profile` — never a mission-owned player character.
- Available capabilities and their configuration.
- Objectives, events, triggers and state-graph transitions.
- Mission rules and restrictions.
- Camera/presentation profile and UI/audio configuration.
- Execution modes and authority declaration (§20).
- Save-state requirements.
- Completion and failure conditions.

### Mission lifecycle

1. Discover the package.
2. Validate the package against its schema.
3. Resolve dependencies and check runtime compatibility.
4. Load mission configuration.
5. Create an isolated mission context.
6. Bind the player by requesting the active avatar through the avatar provider.
7. Activate declared capabilities in dependency order.
8. Load the world and initialize entities and NPCs.
9. Initialize objectives, event subscriptions and the state graph.
10. Start simulation under centrally assigned fidelity tiers.
11. Save mission state inside the mission namespace as required.
12. Complete, fail or exit mission.
13. Release mission-owned resources, subscriptions, entities and capability activations, and revert mission-scoped avatar changes (D-002.3).
14. Destroy the mission context.

A mission must not leave behind global state, event subscriptions, entities or resources after unload. The runtime, not the mission, resolves dependencies, coordinates capability lifecycle, enforces budgets and owns diagnostics.

### Mission isolation

Each mission has its own:

- World context.
- Entity namespace.
- Event namespace.
- Save namespace, keyed by `creatorId::missionId::majorVersion`.
- Objective state.
- Configuration.
- Resource ownership.
- Capability activation list.
- Network state and entity replication identity where an online execution mode is declared.

Player identity, profile and character data remain in L1 and are never part of a mission's namespace; a mission's avatar changes are temporary and reverted at unload. Missions activate only the capabilities they declare. A mission cannot modify another mission's save data or global engine settings. Mission content cannot have unrestricted access to the OS, local files or network.

## 11. Mission package format and installation

Mission packages are portable, versioned and independently installable: a single `mission-name.zero-mission` file, a ZIP-compatible archive with the `.zero-mission` extension. [`MISSION_SPECIFICATION.md`](MISSION_SPECIFICATION.md) §6 is the normative format reference; the tree below is illustrative of its directory names and file roles.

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

`world/level.glb` is the canonical glTF 2.0 / GLB interchange for scene structure, meshes, materials, animations and skins. `mission.json` is the declarative entry point and must contain an objective/event graph, never executable script. JSON is the canonical machine-readable mission definition and JSON Schema validates structure before installation and load.

The manifest declares the avatar binding (`active_profile`), camera profile and execution modes alongside identity, versions, capabilities, dependencies, permissions, size and integrity metadata; the real schema must define exact version ranges, dependency requirements, compatibility rules and supported execution modes. The bundled Building Escape mission uses exactly this format and the same loader as community missions.

### Manifest

Contains, in addition to the fields fixed by [`MISSION_SPECIFICATION.md`](MISSION_SPECIFICATION.md) §6:

- Mission ID and creator ID (composite namespace `creatorId::missionId::majorVersion`).
- Mission name and description.
- Package version, format and format version.
- Minimum compatible runtime version.
- Supported platform.
- Required capabilities and capability version constraints.
- Dependencies.
- Player configuration, including `avatar_binding: active_profile`.
- Presentation configuration, including the camera profile.
- Execution modes and maximum players.
- Package size.
- Entry point (`mission.json`).
- Asset references.
- Permissions.
- Content rating.
- Integrity metadata and optional signature information.

### Installation workflow

1. Find the mission (player opens the browser or selects a mission).
2. Download the package to a temporary staging directory.
3. Verify integrity, and authenticity where official signatures are available.
4. Check runtime compatibility.
5. Check required capabilities.
6. Check assets and dependencies.
7. Validate configuration, schema and references.
8. Install into the mission library (safe extraction, then commit).
9. Launch offline where supported.

Installation is transactional: staging → compatibility/dependency checks → integrity → validation → safe extraction → commit. Incomplete or invalid packages never become active installed missions. See [`MISSION_SPECIFICATION.md`](MISSION_SPECIFICATION.md) §7 for the normative sequence.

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

Advanced capability development is a separately reviewed, versioned and trusted-channel distribution path, not an ordinary mission package. Restricted portable scripting remains a later investigation with explicit permissions, resource limits and a carefully defined API; none is part of v1. Ordinary mission logic stays declarative.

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

Script-bearing formats are denied: reject `.gd`, `.gdc`, `.gdextension`, `.so`, `.dll`, `.exe`, `.apk`, `.jar`, `.py`, `.js` execution, script-bearing `.tscn`/`.tres`, shaders used as executable content and arbitrary `res://`/`user://` references. The mission entry point must be a declarative `mission.json` objective/event graph. Packaged asset extensions are restricted to an allowlist. **Godot `EditorPlugin` GDScript is authoring-time only and is never packaged or executed as mission content.**

### Mission identity and save namespace

Mission identity is composite and namespaced: `creatorId::missionId::majorVersion`. Install-time collision rejection is mandatory. Saves are keyed by that composite namespace. Updates preserve the save namespace; a major-version change creates a new namespace and must use an explicit migration or preserve the old save.

### Installed package verification

"Installed package verification" is a **local** integrity check. It must not require an online service for offline missions.

### Updates and removal

Mission manager supports version checks, package updates, update rollback, dependency resolution, uninstallation, orphaned asset cleanup, save compatibility checks and installed package verification. Updates must not silently destroy player progress; an update that cannot migrate safely is rejected with a structured diagnostic and the existing player progress is preserved.

## 12. ZERO Creator Plugin (Godot EditorPlugin)

The v1 creation environment is the **ZERO Creator Plugin**: a Godot `EditorPlugin` written in GDScript that adds a `ZERO CREATOR` section to the existing Godot editor. It replaces the earlier standalone-desktop-studio concept. A separate Mission Studio is deferred pending proven creator need (§2.2, §24).

### Editor areas (`ZERO CREATOR` docks)

The plugin adds these sections while reusing Godot's 3D viewport, scene hierarchy, inspector, animation tools, asset importing, physics inspection and play-in-editor testing environment. A custom 3D editor is not built.

- **Mission Configuration** — identity, versions, dependencies, mission rules.
- **Player Configuration** — `avatar_binding: active_profile`, spawn point and equipment policy; never a mission-owned player character.
- **Capabilities** — browse, enable/disable, configure, inspect dependencies, validate compatibility and preview registered controls.
- **Camera and Views** — select a presentation profile (§13.1), not a gameplay capability.
- **Objectives / Event Graph** — objective graph, event graph, triggers, state transitions, completion and failure conditions.
- **AI Configuration** — patrol routes, perception settings, behaviour graphs, search patterns and investigation rules.
- **Physics Configuration** — object properties, collision visualization and mechanism constraints.
- **UI and Controls** — contextual actions, mission HUD, control layouts, interaction prompts and accessibility configuration.
- **Multiplayer Configuration** — declared execution modes and authority model (§20).
- **Mission Testing** — play-in-editor, simulation pause and step, time scaling, entity/physics/AI/physiology inspection, event logs and performance profiling.
- **Validation** — schema, reference, capability and compatibility checks.
- **Export Mission** — produce a `.zero-mission` package in the shared format.

### Shared runtime contracts

The plugin and the Android game use the same schemas, capability definitions, asset conventions and simulation interfaces. The plugin must not invent a separate mission format the game interprets differently, and it must not reimplement simulation: **there is no second simulation engine**. Where practical, play-in-editor uses the same simulation code as the mobile runtime; the editor may add diagnostics only, and mission behaviour remains compatible with the mobile runtime. Plugin GDScript is **authoring-time only** and is never packaged or executed as mission content.

### Authoring format and extensibility

Authored content is saved as JSON with JSON Schema validation; 3D scenes, meshes, materials, animations and skins use glTF 2.0 / GLB as the canonical interchange. Three extensibility levels are supported:

1. **Mission configuration:** select existing capabilities, configure them, place objects and characters, build objectives and rules — no programming.
2. **Mission logic:** visual event graphs, state machines and approved actions (for example, door mechanism → power supply → puzzle condition → escape objective).
3. **Advanced capability development:** experienced developers create new capabilities through an approved SDK/extension interface with compatibility checks, security restrictions, testing and platform validation — separately reviewed, versioned and distributed through trusted channels, never an ordinary mission package.

Arbitrary native code stays out of ordinary mission packages. Godot is the first supported authoring environment, not a requirement of the package format; other tools may export into the same format later but cannot submit an arbitrary game as a mission. React, Electron and Tauri are not introduced in v1. A standalone Mission Studio remains a future consideration only if real creator feedback proves a need.

## 13. Dynamic controls and UI

Controls are capability-driven. A mission does not define arbitrary low-level input handling; it requests registered actions from capabilities.

A driving capability registers steer left/right, accelerate, brake, handbrake and exit vehicle; a stealth capability registers crouch, hide, lean and quiet movement. Camera framing is a **presentation profile** selected by the mission (§13.1), not a capability action and not a new gameplay system. UI decides presentation on the current device.

### Control architecture

Separate:

1. Physical input.
2. Input mapping.
3. Gameplay action.
4. Capability action.
5. UI presentation.

Same gameplay action can be activated by touchscreen, keyboard, controller or future devices.

Interface supports contextual controls, expandable action groups, configurable positions and sizes, sensitivity settings, accessibility options and device-specific layouts. Controls appear only when relevant and available.

### 13.1 Camera and presentation profiles

Camera/presentation systems are separate from gameplay capabilities. A mission selects one supported profile:

- Third-person (exploration/action).
- First-person (immersive simulation).
- Side-on / 2.5D (fighting/platform).
- Vehicle chase (racing/pursuit).
- Cockpit (vehicle simulation).
- Top-down (tactical/puzzle).

Profiles are **presentation-only**: they change framing and interface, not gameplay rules, simulation authority or available actions. A different camera does not create a new gameplay system. The profile interface must be stable so future camera types can be added without rewriting the mission runtime, and presentation continues to read simulation state as the source of truth. L4 selects the profile; L5 renders it. See [`MISSION_SPECIFICATION.md`](MISSION_SPECIFICATION.md) §4.

## 14. Simulation fidelity and performance

Use tiered simulation fidelity.

Tier 1 Critical simulation: high accuracy/frequent updates where outcome directly affects gameplay — player movement, active injury, nearby object interaction, immediate collision, active vehicle handling.

Tier 2 Nearby world simulation: moderate detail for nearby NPCs and objects — perception, object movement, environmental interactions, nearby mechanisms.

Tier 3 Distant simulation: reduced-rate simplified updates plus event-driven wake — distant NPC schedules, off-screen changes, unobserved activity.

Tier 4 Dormant simulation: zero continuous simulation; wakes only on explicit events — unloaded areas, inactive entities, dormant objects.

Tier 1–4 describe simulation fidelity. Tier A/B/C below describe operational degradation states; the two scales are distinct.

### Scheduler contract

- **L5 Presentation and Platform, at the engine-host edge, owns fidelity-tier assignment and budget enforcement (D-002.1).** Budgets and the degradation policy are enforced centrally, not by a per-mission context, a capability or the simulation systems being governed.
- **L4 Mission Runtime** supplies mission importance through an explicit interface.
- **L5 presentation** supplies visibility through an explicit interface.
- **L2 Simulation systems** expose a fidelity-tier interface so the central scheduler can change their fidelity.

Tier assignment uses **relevance + distance + visibility + mission importance**, never distance alone. A distant mission-critical NPC may still need simulation. Capabilities and missions do not decide their own budgets or degradation policy.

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

These are provisional baseline targets to validate during early device validation, not measured results. A later baseline task must establish measured results on real hardware; subsequent device work must compare against these thresholds, not merely record numbers.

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

Degradation tiers are operational pass/fail states enforced by the L5 host scheduler:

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
| Identity, profile, selected body, appearance, equipment and progression | L1 Avatar Profile (player-owned) |
| Injury, bleeding, pain, consciousness, death, fatigue, hydration, temperature stress and medical treatment | L2 Physiology simulation |
| Object manipulation and pushing/pulling/lifting/carrying; object mass and contacts | L2 Physics + interaction affordance system |
| Locomotion and stealth effects | L2 Character locomotion + perception (not capability state) |
| Driving, vehicle damage and fuel | L2 Vehicle dynamics + physics |
| Audio propagation | L2 Simulation (audio propagation system) |
| Audio playback | L5 Presentation |
| Lighting and visibility | L2 Environment simulation |
| Rendering and HUD rendering | L5 Presentation |
| Mission UI configuration | L4 Mission runtime |
| Mission progress and objective state | L4 Mission runtime |
| Network ownership | `SimulationAuthority` (`LocalAuthority` offline / `NetworkAuthority` online) |
| Input mapping | L5 Presentation and Platform |
| Physical input detection | L5 Presentation and Platform (platform edge) |
| Fidelity-tier assignment and budget enforcement | L5 Presentation and Platform (central scheduler) |
| Package metadata | Package manager |
| Player data and progress | Player data store, separate from mission packages |

### 15.5 Event-driven communication

Use events for decoupled communication: character injured, door opened, object moved, NPC detected player, vehicle damaged, objective completed, character died. Events have schemas, ownership and lifecycle rules. Use direct calls for tightly coupled operations. Do not turn the engine into an untraceable event bus.

### 15.6 Versioned interfaces

Capabilities, mission schemas, package formats and editor APIs have explicit versions. Runtime validates compatibility and provides migration where possible. If migration is impossible, the runtime **rejects the mission load or update with a structured diagnostic**; it must never silently discard or overwrite player progress.

### 15.7 Isolation and fault containment

A failure in one mission must not corrupt another mission or global player data. A failed capability produces controlled error and clear diagnostic. Invalid packages are rejected before execution. Mission state isolated from global account and platform state.

### 15.8 Observability

Structured diagnostics for mission loading, capability activation, entity creation, physics errors, AI decisions, simulation state changes, save/load, package validation and performance bottlenecks. L5 owns engine/host diagnostics and L4 owns structured mission-scoped diagnostics through one controlled contract; the ZERO Creator Plugin exposes useful diagnostics without requiring source inspection. Diagnostics must not become an unrestricted mission API or expose another mission's data.

## 16. Data architecture

Separate data categories:

- **Engine data:** internal runtime definitions and system configuration.
- **Capability data:** manifests, configuration schemas, supported actions.
- **Mission data:** world setup, objectives, events, entities, configuration.
- **Player data:** settings, installed missions, local progress, preferences.
- **Avatar / character data:** the player-owned Avatar / Character Profile — identity, appearance, selected body model, equipment, skills, applicable attributes and persistent simulation state where supported. L1 is its sole owner; a mission never holds or persists it.
- **Distribution metadata:** publisher identity, versions, descriptions, compatibility, release info.

Never mix player save data with mission package contents. Mission updates must not overwrite player progress. Mission-applied avatar changes are temporary, mission-scoped and reverted on unload (D-002.3). See [`MISSION_SPECIFICATION.md`](MISSION_SPECIFICATION.md) §2 and §8.

## 17. First official mission: Building Escape

The first mission is the default offline experience, bundled with the game and playable immediately after installation. It must not require an account, internet access, mission download, server or multiplayer connection.

### Story premise

The player uses the avatar from their active profile (`avatar_binding: active_profile`), not a mission-supplied character. The scenario frames that character as an ordinary person in everyday clothing — for example a T-shirt, combat jeans and a cap — rather than a fully equipped soldier; the mission may apply temporary outfit and equipment restrictions, reverted on unload, but never replaces identity. Emphasize observation, decision-making, movement, stealth, environmental interaction and survival.

### Gameplay

The player can explore rooms/corridors, observe enemy behaviour, hide, crouch, move quietly, search objects, open/close doors, lock or barricade doors where possible, move furniture, find equipment, solve environmental puzzles, discover alternative routes, use objects to distract pursuers and escape through different routes. Do not force shooting. Combat, if present, is optional or limited.

### Recommended initial scope

- One building floor.
- Four to six rooms.
- One or two corridors.
- One player using the active-profile avatar.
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

Driving, multiplayer, advanced surgery, organizations and complex combat are not required. Building Escape uses the same `.zero-mission` format and loader intended for community missions; it is the reference implementation of the framework, not an exception to it.

## 18. Future mission examples

These examples are capability compositions, not separate engines or story-specific character replacements. All use the same player-owned avatar bound from the active profile; they differ in environment, capabilities, objectives and camera/presentation profile. The capabilities named are candidates from the long-term catalogue (§9), introduced only when a concrete requirement and contract exist.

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

Further compositions from the vision: a side-on fighting mission (melee, locomotion, block/dodge, injury, side-on camera, enemy AI, match objectives); an asphalt-style racing mission (vehicle simulation, racing, vehicle damage, racing AI, vehicle cameras, checkpoints, race HUD); a secret laboratory escape (movement, object manipulation, physics puzzles, an abstract fictionalized chemistry puzzle, inventory, investigation). No example introduces a mission-owned player character or real explosive content.

## 19. Character progression and long-term systems

May support persistent characters, skills/experience, equipment progression, specialization, medical history, relationships, team membership, assignments, reputation and mission consequences. All progression is optional and mode-dependent. **Identity and progression belong to the player-owned Avatar Profile (L1):** a mission never supplies, replaces or silently persists a character. Missions may apply temporary, mission-scoped conditions that are reverted on unload (D-002.3). Do not force one progression system.

## 20. Execution modes and network authority

Multiplayer is an **execution mode of the same mission framework**, not a separate mission architecture. A mission declares `execution.modes` (offline, online or both), `maximum_players`, and for online mode a `network_model` such as `server_authoritative`. See [`MISSION_SPECIFICATION.md`](MISSION_SPECIFICATION.md) §5 for the declaration contract.

Gameplay systems depend on the `SimulationAuthority` abstraction, not on a concrete network implementation:

- **`LocalAuthority` (offline):** the player's device owns simulation. This is the default; installed missions play with no account, internet connection, server or multiplayer connection.
- **`NetworkAuthority` (online):** an authoritative server owns position validation, combat outcomes, injury calculations, inventory changes, objective completion, vehicle state and match results. Clients send input intentions and receive authoritative state; client state is never trusted.

Physiology computes injury consequences under either mode; online, the server owns final injury state. This changes *where* truth is held, not *which system* determines the consequence (rule 23). Entity network identities, ownership, state serialization and replication interfaces are part of the early design contract, not a later retrofit. In online execution each participant brings their own permitted avatar; missions control roles and permitted actions, not identity.

**Explicit v1 boundary:** no matchmaking, dedicated server infrastructure or account backends for the first offline release. Network access remains non-grantable in the first runtime; future online missions require explicit user consent and allowlisted domains. The concrete method surface, serialization format and replication protocol of `SimulationAuthority` are not specified by this architecture and must not be invented. Organizations, roles and web dashboards remain later considerations and never first-release dependencies.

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

**Content-safety rule:** chemistry and science puzzles must use abstract, fictionalized reactions and conditions only. Real explosive formulations, precursor lists and construction instructions are forbidden in mission content, documentation examples and capability configuration (§7, rule 22). Editor-plugin GDScript is authoring-time only and never part of a distributed package.

## 22. Testing and quality assurance

Engine tests: physics correctness, character state transitions, injury calculations, event lifecycle, resource cleanup, save/load integrity, capability activation/shutdown.

Mission tests: package validation (including JSON Schema), dependency resolution, objective progression, completion, failure, save compatibility, unload/reload, avatar binding and restoration of temporary profile changes on unload.

Capability tests: 11-field contract validation, stateless façade behaviour, dependency failures, resource-budget declarations and declarative save/network interface descriptors.

Presentation tests: camera profile switching without identity or gameplay change; HUD and prompt rendering from simulation state; Humanoid Rig Contract compatibility across avatars.

Execution-mode tests: `LocalAuthority` offline isolation, declared `NetworkAuthority` mode boundaries and entity identity/replication interfaces; no v1 dependency on matchmaking, dedicated servers or account backends.

Creator-plugin tests: mission serialization, undo/redo, asset references, `.zero-mission` export/import round-trip, schema validation and runtime compatibility (replacing the former standalone-editor test category).

Visual tests: character proportions, animation quality, lighting, object interactions, collision alignment, mobile UI, performance/readability.

Device tests: low-end/mid-range/high-end Android, different screen sizes/aspect ratios, memory-constrained devices, offline operation, interrupted installation and interrupted updates.

## 23. Recommended implementation technology

Initial project:

- **Godot 4.7.2 stable** for the game runtime and the ZERO Creator `EditorPlugin`; Godot 4.8 beta is rejected as a production baseline.
- GDScript for initial engine systems and capability integration.
- glTF 2.0 / GLB for canonical 3D interchange; JSON and JSON Schema for mission definitions.
- Blender (optional) for 3D asset creation and procedural asset generation; Blender Python API for automated asset pipelines where used.
- MPFB2 as a possible human-character base-mesh workflow (optional, unverified with Blender 5.3.0).
- Git for source control.
- Android SDK and ADB for Android builds and testing.

The tools above are recommended options, not a fixed dependency set. In particular, Blender is optional and listing it here does not make it a project dependency; see §23.1. No custom 3D editor is built; React, Electron and Tauri are not introduced in v1.

Godot **4.7.2 stable** is the pinned engine baseline. Export templates, JDK, NDK and CMake versions follow that pin. The Compatibility renderer is the initial candidate/default to validate, not an unconditional final pin; the final renderer choice is pinned after device validation. Validate the development laptop and actual Android devices; renderer choice on one does not prove the other.

The v1 authoring environment is a Godot `EditorPlugin` over the shared mission contracts, not a separate desktop application; a standalone Mission Studio is deferred pending proven creator need (§12). **Do not create two independent simulation engines.** The next technical design artifacts are [`MISSION_SPECIFICATION.md`](MISSION_SPECIFICATION.md) and [`CAPABILITY_API.md`](CAPABILITY_API.md); they define the contracts the plugin and runtime share.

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

The following 12-phase order is **authoritative** and supersedes the former Phase 0–8 roadmap (which is historical only; its Phase 5 standalone Mission Studio is replaced by the Godot Creator Plugin). This is a design plan; it makes no claim that implementation exists.

1. Player profile and persistent avatar system.
2. Character rig contract and movement controller.
3. Interaction and physical object systems.
4. Capability registry and contextual action UI.
5. Mission manifest, loader and isolated mission context.
6. Building Escape as a packaged offline mission.
7. Basic injury, physiology and NPC perception.
8. ZERO Mission Creator plugin.
9. Mission validation and package exporter.
10. Installable community missions.
11. Additional capabilities: combat, driving, science puzzles (abstract and fictionalized only, §7).
12. Online simulation authority and multiplayer services (declared execution mode; no v1 matchmaking, dedicated server infrastructure or account backend).

Manifest and loader work must be early enough that Building Escape uses the same format as community missions. The Creator plugin initially supports a limited capability set. A standalone Mission Studio is not part of this order; it is considered only if real creator feedback proves a need.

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
22. **Never allow mission packages to become independent applications.** Packages contain content, configuration, objectives, event graphs and references to approved capabilities, not unrestricted executable code. Essential for security, compatibility and maintenance. Science and chemistry puzzles must use abstract, fictionalized reactions and conditions: no real explosive formulations, precursor lists or construction instructions in mission content, examples or capability configuration.
23. **The simulation must own the truth.** Visual layer never decides injury/unconscious/dead. Physiology owns those states. Physics owns physical outcomes. Mission interprets outcomes for objectives.
24. **Build the Godot `EditorPlugin` authoring tool and the Android runtime around the same contracts.** Shared schemas, capability definitions, asset conventions and simulation interfaces are essential; a standalone desktop Mission Studio is deferred, not a v1 requirement.
25. **Build the first mission as the reference implementation.** Building Escape demonstrates architecture, not bypasses it. If a feature cannot be expressed through the intended framework, examine the framework.

## Product summary

ZERO is a simulation-driven mission platform built on Godot 4.7.2 stable, in which the engine provides reusable systems for human behaviour, physical interaction, environmental simulation, AI, injury, survival and mission execution.

The Android game provides player experience and offline runtime. The Godot Creator `EditorPlugin` provides authoring, testing, validation and export in the same engine. The optional ecosystem allows official and community creators to distribute independent installable experiences.

First built-in mission is an offline building-escape scenario using the player's active-profile avatar and the same `.zero-mission` format and loader as community missions.

Long-term ambition is not merely more levels; it is a platform where new experiences are built from reusable simulation capabilities without a new game engine for every mission. ZERO owns the runtime, simulation systems, capability standards, mission package specification, creator SDK and editor extension — not every creator tool.

## Five architectural decisions to enforce strongly

These are the same constraints as rules 21–25 above, stated in the form used by the vision:

1. **Never confuse a capability with a mission.** Driving is a capability; police pursuit is a mission. Same driving capability reusable in racing, escape, transport or community missions.
2. **Never allow mission packages to become independent applications.** Packages contain content, configuration, objectives, event graphs and references to approved capabilities, not unrestricted executable code. Essential for security, compatibility and maintenance.
3. **The simulation must own the truth.** Visual layer never decides injury/unconscious/dead. Physiology owns those states. Physics owns physical outcomes. Mission interprets outcomes for objectives.
4. **Build the Godot `EditorPlugin` authoring tool and the Android runtime around the same contracts.** Shared schemas, capability definitions, asset conventions and simulation interfaces are essential; a standalone desktop Mission Studio is deferred, not a v1 requirement.
5. **Build the first mission as the reference implementation.** Building Escape demonstrates architecture, not bypasses it. If a feature cannot be expressed through the intended framework, examine the framework.

## One important distinction about realism

Position ZERO as a **believable real-world simulation**, not a claim that every subsystem is scientifically complete.

Physiology models blood loss, injury severity, consciousness and treatment consequences at a gameplay-appropriate level; not a complete human physiological model. Physics makes weight, friction, momentum and manipulation meaningful without molecular simulation. Goal: consequences are consistent, understandable and believable.

Science and chemistry puzzles follow the same principle: abstract, fictionalized reactions support the puzzle; real explosive formulations, precursor lists and construction instructions are never included (rule 22, §7).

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

After that works, extend the Creator plugin and add capabilities in the authoritative 12-phase order (§24). A standalone Mission Studio remains deferred pending proven creator need.

Strongest recommendation: make **simulation runtime and mission architecture the foundation**, not the editor. The Godot Creator Plugin exposes that foundation to creators; runtime makes experiences possible. This is the distinction between a game with a level editor and a genuine mission-driven platform.
