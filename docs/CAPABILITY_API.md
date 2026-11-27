# ZERO Capability API

Document version: 1.0.0
Date: 2026-11-27
Document type: Authoritative design specification. It defines intended contracts and constraints; it does not assert that any capability, SDK or runtime code exists.
Scope: capability definition, common contract, capability families, state ownership, lifecycle, save/network/permission/budget expectations and extension levels.

Capabilities are the reusable building blocks missions compose. **A capability is a stateless activation/configuration façade over simulation interfaces:** it activates, configures and exposes actions and UI, but never owns, duplicates or writes authoritative state. The owning simulation subsystem remains the single source of truth; a capability may request actions and read state only through explicit interfaces.

All requirements below are design contracts for implementation. Examples are **illustrative** and are not validated schemas.

## Relationship to other documents

- `AGENTS.md` is the authoritative agent contract and source of the non-negotiable rules. If this document conflicts with it, stop and ask for confirmation; after confirmation, `AGENTS.md` wins.
- [`ARCHITECTURE.md`](ARCHITECTURE.md) is the detailed architecture and design reference; this document sharpens the capability-facing contracts without replacing it.
- `todos/TODO.md` is tracked implementation work; it does not define contracts.
- `README.md` is the public project overview.
- Sibling specification: [`MISSION_SPECIFICATION.md`](MISSION_SPECIFICATION.md) defines how missions declare, configure and isolate capabilities.

## 1. Definition and boundaries

A capability is an independently maintained gameplay subsystem exposing supported actions and simulation behaviours — not merely a button. For example, a driving capability would cover vehicle controller, physics integration, vehicle state, inputs and appropriate animations, and would emit supported events; a mission activates and configures it without implementing driving.

A capability must:

- Have a stable unique ID and explicit version.
- Declare dependencies, a configuration schema, actions, events, lifecycle hooks, a save interface, a network interface, a resource budget and permissions.
- Be reusable across multiple missions; the runtime registers and coordinates capabilities without embedding their internal implementation.
- Activate only through declared interfaces and never copy a core gameplay system into mission content.

A capability is **not** a mission. Driving is a capability; a police pursuit is a mission built from it. Combat is optional: missions do not need weapons and the platform must not force a combat or control scheme. New advanced capabilities are introduced only when there is a concrete requirement and a defined contract.

## 2. Common contract

Every capability must define these eleven authoritative top-level fields (field names and purposes from the user vision):

| Field | Purpose |
|---|---|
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

**Predecessor-field crosswalk — retained, not dropped or promoted.** The three fields from the earlier capability contract are retained as explicitly named **sub-declarations inside** the eleven-field contract. They are not new top-level fields:

| Predecessor field | Retained sub-declaration under | Crosswalk |
|---|---|---|
| `runtime interfaces` | `Actions` and `Events` | The interfaces through which declared actions are exposed and events are emitted or consumed; the contract stays at eleven top-level fields. |
| `UI contributions` | `Actions` | UI is the presentation surface of declared player/NPC actions, not a separate contract field. |
| `simulation integrations` | `Dependencies` | The declared simulation systems the façade reads or requests through explicit interfaces; integration never transfers state ownership. |

Field expectations that follow from the project contract:

- **Capability ID / Version:** stable and unique; the runtime validates version compatibility before activation. Breaking changes require a migration strategy.
- **Dependencies:** resolved by the runtime before activation; a missing or incompatible dependency is a controlled error with a diagnostic.
- **Configuration schema:** validated (JSON Schema for mission-facing configuration) before use; a capability cannot invent settings outside the schema.
- **Actions / Events:** actions are explicit player/NPC action declarations with input actions and UI contributions owned through the runtime; events have schemas, ownership and lifecycle rules and stay inside the mission event namespace.
- **Lifecycle:** activation and shutdown are explicit; deactivation releases all stateful subscriptions and resources acquired by the capability.
- **Save interface:** a declarative descriptor of how the authoritative owner persists state and which explicit interface a capability may call. It does not make the capability a state owner or grant write authority; mission-scoped writes remain inside the mission namespace.
- **Network interface:** a declarative descriptor of how the authoritative owner replicates state and of authority rules against the `SimulationAuthority` abstraction. It grants the capability no authority and never names a concrete network implementation.
- **Resource budget:** declares expected cost; the central engine-host scheduler/budget owner at L5 (Presentation and Platform) assigns fidelity tiers and enforces budgets and degradation.
- **Permissions:** deny-by-default; only declared and consented facilities may be used.

## 3. Capability families

Families from the user vision:

- **Character/movement:** Locomotion (walk, run, sprint, jump, crouch, crawl, fall, land, turn); Traversal (climb, vault, swim, step over, balance, parkour); Stealth (hide, lean, visibility, noise, detection, distraction, enemy awareness); Interaction (pick up, inspect, open/close, push/pull, carry, drag, operate).
- **Combat:** Melee (punch, kick, block, dodge, grapple, combinations, hit detection, stamina, recovery); Ranged (aim, weapon handling, ammo, recoil, projectiles, impacts, damage). Combat is optional; a side-scrolling-style fighting experience can use the same character/combat systems.
- **Vehicles:** Vehicle simulation (drive, steer, accelerate, brake, suspension, traction, damage); Racing (laps, checkpoints, timers, positions, AI, finish); Pursuit (awareness, pursuit logic, evasion, roadblocks, escape).
- **Simulation/science:** Physics (mass, weight, force, friction, torque, pressure, momentum, collision, mechanisms); Chemistry simulation (substances, compatibility, reactions, temperature, concentration, conditions); Electrical systems (circuits, switches, voltage, current, supplies, faults); Human physiology (injury, bleeding, pain, fatigue, consciousness, treatment, death).
- **Other families:** Investigation, Communication, Medical, Survival, Equipment, AI, Social, Multiplayer, Environment.

**Most of these families are future modules, not v1 capabilities.** Only capabilities needed for Building Escape are in the first release; every other family is a candidate that requires its own concrete requirement, contract, compatibility checks and validation. A long-term catalogue is not an implementation claim.

**Science-puzzle safety:** a chemistry simulation capability is an abstract, fictionalized puzzle model. It must not provide real explosive formulations, precursor lists or construction instructions. For the chemical-bomb premise, implement an abstract reaction puzzle only; see also the content rule in [`MISSION_SPECIFICATION.md`](MISSION_SPECIFICATION.md).

## 4. Authoritative state ownership

Authoritative state stays with its simulation or runtime owner. A capability only activates, configures and exposes actions/UI, and reads state or requests actions through explicit interfaces. Explicit ownership map from the user vision:

| State / concern | Authoritative owner |
|---|---|
| Identity | Avatar Profile |
| Injury / blood loss | Physiology |
| Movement | Character Movement |
| Object mass | Physics |
| Mission progress | Mission Runtime |
| Network ownership | Network Authority |

Additional ownership retained from the architecture: pushing/pulling/lifting/carrying belongs to physics plus the interaction affordance system; locomotion and stealth effects belong to character locomotion and perception, not capability state; vehicle damage and fuel belong to vehicle dynamics plus physics; audio propagation belongs to simulation while audio playback belongs to presentation; lighting and visibility belong to environment simulation while rendering and HUD belong to presentation; input mapping and physical input detection both live in L5 Presentation and Platform as distinct roles, and capability input actions are declared in L3.

Presentation consumes simulation state and is never the source of truth. Visual injury reflects physiology/damage state; the visual layer never decides injury, unconsciousness or death.

## 5. Lifecycle, save and network expectations

**Lifecycle:** the runtime resolves dependencies and activates a declared capability in dependency order with validated configuration. Activation registers the capability's input actions, UI contributions and event subscriptions. Shutdown or mission unload reverses this: the capability releases every resource, entity, subscription and UI/input contribution it acquired, with no global state left behind. A failed capability produces a controlled error and clear diagnostic; diagnostic interfaces must not become an unrestricted mission API or expose another mission's data.

**Save interface:** a capability does not own authoritative save state. Persistent simulation or character state is written by its authoritative owner through defined interfaces, and all mission-scoped writes stay inside the mission save namespace keyed by `creatorId::missionId::majorVersion`. Player data, character data and package content remain separate. Updates preserve progress; if migration is impossible, the load or update is rejected with a structured diagnostic rather than discarding player data.

**Network interface:** a capability declares replication and authority rules against `SimulationAuthority`, with `LocalAuthority` for offline play and `NetworkAuthority` for online play. Offline execution needs no connection, account or backend. Online, the authoritative server owns position validation, combat outcomes, injury calculations, inventory changes, objective completion, vehicle state and match results; clients send input intentions and receive authoritative state. Physiology computes injury consequences in either mode, with the server owning final injury state online. Entity network identities, ownership, state serialization and replication are explicit interfaces. No matchmaking, dedicated server infrastructure or account backend is part of the first offline release.

## 6. Permissions and resource budgets

Permissions are **deny-by-default**. The package manager / runtime validator is the grantor; any grantable permission beyond defaults needs manifest declaration and user consent at install or first activation.

- Grantable-by-default basics: audio playback, haptics, localized assets, save within the mission namespace and read of packaged allowlisted assets.
- Non-grantable in the first runtime: native code, OS commands, process spawning, unrestricted filesystem access, unrestricted network, raw sockets, arbitrary `res://`/`user://` writes and user save data outside the mission namespace.
- Network access is non-grantable for the first offline runtime; future online missions require explicit user consent and allowlisted domains.
- A capability never uses its interface to widen a mission's permissions or to reach another mission's data.

A declared resource budget is an expected cost, not a self-assigned limit. The central engine-host scheduler/budget owner at L5 (Presentation and Platform) owns fidelity-tier assignment and budget enforcement using relevance, distance, visibility and mission importance — never distance alone. Simulation fidelity is configurable and performance-aware: avoid unnecessary physics bodies, use simplified collision, level-of-detail and event-driven state changes, and limit expensive per-frame work. The provisional Android targets in `AGENTS.md` (p95 frame time, peak memory, hitches, core utilisation and package sizes) are baseline targets to validate on real hardware; degradation steps A/B/C and the mission-completable-at-C pass rule remain binding. Capabilities and missions do not decide their own degradation policy.

## 7. Extensibility and authoring

Three levels of extensibility are defined:

1. **Mission configuration:** select existing capabilities, configure them, place objects and characters, and build objectives and rules. No programming.
2. **Mission logic:** visual event graphs, state machines and approved actions (for example: door mechanism → power supply → puzzle condition → escape objective).
3. **Advanced capability development:** experienced developers create new capabilities through an approved SDK/extension interface with compatibility checks, security restrictions, testing and platform validation.

Arbitrary native code stays out of ordinary mission packages. Advanced extensions are **not** ordinary mission packages: they are separately reviewed, versioned and distributed through trusted channels. Restricted portable scripting is a later investigation, not v1. The v1 authoring environment is a Godot `EditorPlugin` written in GDScript; that plugin GDScript is **authoring-time only** and is never packaged or executed as mission content. Godot is the first supported authoring environment, not a requirement of the mission package format.

Use Godot Nodes, Resources and scene composition to implement capabilities; do not build a custom ECS or dependency-injection framework without evidence. GDScript is the initial language for engine systems and capability integration. The exact engine version and renderer decision are governed by `AGENTS.md`; this specification does not redefine them.

## 8. Versioning and scope discipline

Capability IDs, versions, schemas and interfaces are explicit and validated for compatibility by the runtime. Breaking changes require a migration strategy, and an impossible migration rejects the load or update with a structured diagnostic. No subsystem is implemented merely because it might be useful someday; a family in section 3 becomes a capability only when a concrete requirement and defined contract exist.
