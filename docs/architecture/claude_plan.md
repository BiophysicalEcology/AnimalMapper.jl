# AnimalMapper.jl — Architecture and Package Boundary Plan

*Written from the perspective of a high-level Julia programmer optimizing for extensibility and scalability.*

---

## Context

AnimalMapper.jl is the integrator package that couples microclimate physics (MicroclimateMapper), heat exchange (HeatExchange), behavioural control (BiophysicalBehaviour), and metabolic life-cycle models (DEBtool_J) to produce mechanistic animal niches over space and time. The package is currently a skeleton — well-organised folders, no implementation. The architecture decisions made now will determine whether this becomes a composable Julia ecosystem or a monolith that's hard to extend.

The core tension is: which logic belongs in the supporting packages (DEBtool_J, BiophysicalBehaviour) and which belongs in AnimalMapper as the integrator? The guiding principle is **separation of physical/biological theory from ecological coupling**. Supporting packages should be independently useful and testable; AnimalMapper should be thin orchestration that composes them.

---

## High-Level Plan of Attack

### Phase 0 — Define the contract (interfaces and abstract types)
Before any implementation, define the abstract types and required methods that all pluggable components must satisfy. These live in `src/AnimalMapper.jl` and the relevant sub-files. This is the most important architectural decision — everything else dispatches against these.

### Phase 1 — Static heat budget + behaviour loop (no DEB)
Build the minimal end-to-end pipeline: microclimate forcing → BiophysicalBehaviour thermoregulation → body temperature time series → activity time, water loss, and static metabolic rate (via BiologicalScaling). This is a direct Julia port of the NicheMapR ectotherm.R core loop without DEB. Validates the AnimalMapper time-loop structure and MicroclimateMapper interface.

### Phase 2 — DEB integration (standard std model)
Wire DEBtool_J into the time loop. The body temperature and food availability from Phase 1 feed the DEB ODE; DEB outputs metabolic heat and size back to the heat budget. This is the bidirectional coupling. Requires extending DEBtool_J with auxiliary outputs (heat production, mass fluxes) so the heat budget model can consume them.

### Phase 3 — Life stage management
Implement stage-specific parameter variation, life stage transitions that change which model runs (e.g. egg cannot thermoregulate, pupa stays underground), and the interface that lets AnimalMapper switch parameter sets mid-simulation.

### Phase 4 — Behavioural extensions (DEB state → behaviour)
Extend BiophysicalBehaviour's ectotherm/endotherm models so they can receive metabolic state signals (hydration, hunger, reproductive state). AnimalMapper bridges the DEB state → behaviour signal translation.

### Phase 5 — Reproductive phenology
Photoperiod-driven reproductive state transitions, clutch dispensing from the E_R buffer, and the ovoviviparity coupling (embryo inside mother shares mother's body temperature).

### Phase 6 — Thermal performance integration
Body temperature trajectories → thermal performance curves and thermal death time (TDT) curves via ThermalPhysiology.jl.

### Phase 7 — Spatial mapping
Grid-based simulation via MicroclimateMapper raster interface.

---

## Package Boundary Decisions

### What to Add to DEBtool_J.jl

DEBtool_J.jl should contain **all theory that is intrinsic to DEB models** regardless of what drives the environment. These additions do not require knowledge of heat budgets or microclimate.

#### 1. Auxiliary theory outputs (`src/animals/auxiliary.jl`)
Currently, `d_sim` computes only the 4 core state derivatives (dE, dL, dE_H, dE_R). Add a function:

```julia
auxiliary_state(state, par, mode, TC, f_t) -> NamedTuple
```

Returning all derived quantities per DEB auxiliary theory:
- Mass fluxes: food assimilation, O₂ consumption, CO₂ production, H₂O production, N-waste
- Powers: assimilation, dissipation, growth, maintenance, maturation, reproduction
- **Metabolic heat production** (`heat_production` field — this is what AnimalMapper feeds to HeatExchange)
- Entropy production
- Dry mass, wet mass (without stomach)

This is pure DEB mathematics and belongs squarely in DEBtool_J.

#### 2. Stomach model (`src/animals/stomach.jl`)
New state variable `E_S` (energy content of stomach). Adds `dE_S` to the ODE. Feeding is then driven by stomach satiation rather than a fixed functional response. The functional response `f_t` becomes an output of the stomach model rather than an external input. Dispatch variant:

```julia
d_sim(state, tr, m::DEBAnimal{<:WithStomach}, me, t)
```

#### 3. Starvation rules (`src/animals/starvation.jl`)
Dispatch variants for when E → 0:
- Type I: shrink structure (dL < 0) consuming structural mass
- Type II: use E_R buffer before structure
- Flagged via a type parameter on `DEBAnimal`, so it's zero-overhead when not used

#### 4. Aging model (`src/animals/aging.jl`)
Additional state variable for cumulative damage (q-acceleration damage). Affects survival probability. Already has a `survival_probability.jl` stub — extend it here.

#### 5. Ovoviviparity DEB variant (partial)
The pure DEB part of ovoviviparity: an embryo that receives resources from maternal E_R at a rate determined by the clutch model. The **temperature coupling** (embryo experiences mother's body temperature) lives in AnimalMapper, not here. DEBtool_J handles the resource flux equations.

#### 6. `InteractiveEnvironment` type
Un-comment and complete the currently commented-out `InteractiveEnvironment` struct in `environment.jl`. This is the environment type where temperature and food are not pre-interpolated but computed externally at each step — exactly what AnimalMapper needs for the bidirectional coupling.

```julia
struct InteractiveEnvironment <: AbstractEnvironment
    # temperature and food provided by a callback at each timestep
    # rather than interpolated from pre-computed arrays
end
getattime(e::InteractiveEnvironment, x, t) = e.callbacks[x](t)
```

#### What NOT to move into DEBtool_J
- Photoperiod-driven reproductive state: environmental coupling, belongs in AnimalMapper
- Clutch dispensing timing: ecological scheduling, belongs in AnimalMapper  
- Vivipar temperature coupling: requires simultaneous heat budget, belongs in AnimalMapper
- Feeding driven by activity availability: coupling between behaviour and DEB, belongs in AnimalMapper

---

### What to Add to BiophysicalBehaviour.jl

BiophysicalBehaviour.jl should contain all **behavioural control theory** — the logic of "given organism state X and environment Y, what does the animal do?". It should NOT depend on DEBtool_J (that would create an upward dependency). Instead, define abstract signal types here that AnimalMapper populates.

#### 1. Abstract metabolic state signals (`src/signals.jl`)
```julia
abstract type AbstractMetabolicSignal end
struct DehydrationSignal <: AbstractMetabolicSignal; level::Float64 end   # 0-1
struct HungerSignal      <: AbstractMetabolicSignal; level::Float64 end   # 0-1
struct ReproductiveSignal <: AbstractMetabolicSignal; active::Bool end
```

These are simple value types — no DEBtool_J dependency. AnimalMapper extracts these from DEB state and passes them to BiophysicalBehaviour.

#### 2. Extend ectotherm thermoregulation to receive metabolic signals
Currently `thermoregulate(...)` takes organism traits + environment. Extend the dispatch signature:

```julia
thermoregulate(ecto::Ectotherm, ctrl::RuleBasedSequentialControl, 
               traits, env, signals::NTuple{N, AbstractMetabolicSignal})
```

Behavioural responses:
- `DehydrationSignal` high → increase panting threshold, trigger retreat sooner
- `HungerSignal` high → extend active period, accept higher thermal risk
- `ReproductiveSignal` → modify shade preference for gravid females (thermal optimum for embryos)

#### 3. `ResponsiveActivity` improvements
The `ResponsiveActivity` type already exists. Wire it to the metabolic signals so animals can extend activity windows when hungry.

#### 4. What NOT to add to BiophysicalBehaviour
- The actual DEB state extraction logic → belongs in AnimalMapper (it knows about DEBtool_J)
- Photoperiod calculation → belongs in AnimalMapper
- The time-step loop → belongs in AnimalMapper

---

### What Lives in AnimalMapper.jl

AnimalMapper.jl is the orchestrator. It should be relatively thin — mostly composition of the other packages via well-defined interfaces.

#### Core interface types (`src/problem.jl`)
```julia
abstract type AbstractAnimalMetabolism end
abstract type AbstractLifeCycle end

struct AnimalProblem{M, B, E, L, P}
    metabolism::M    # DEBAnimal, StaticMetabolism, or NullMetabolism
    behavior::B      # OrganismTraits from BiophysicalBehaviour
    environment::E   # MicroclimateData from MicroclimateMapper
    lifecycle::L     # LifeStageMap: stage → parameter set
    parameters::P    # merged parameter NamedTuple
end

solve(prob::AnimalProblem; kwargs...) -> AnimalSolution
```

Multiple dispatch on `metabolism` type is the primary extensibility axis. Adding a new metabolic model means defining a new type and the relevant `d_metabolism`, `metabolic_heat`, and `body_size` methods — nothing else changes.

#### Time loop engine (`src/simulation/`)
The hourly simulation loop. Dispatch structure:

```julia
# One time step
step!(state, prob::AnimalProblem, t) -> state
```

Internal sequence per step:
1. `get_microclimate(prob.environment, t)` → raw microclimate variables
2. `check_lifestage(prob.lifecycle, state)` → possibly swap parameter set
3. `extract_signals(state)` → `NTuple{N, AbstractMetabolicSignal}`  (AnimalMapper's bridge)
4. `thermoregulate(prob.behavior, microclimate, signals)` → body temperature, activity state, microclimate experienced
5. `food_availability(activity_state, microclimate, prob)` → `f_t` (functional response)
6. `step_metabolism!(state.metabolism, T_body, f_t, dt)` → updates DEB state
7. `metabolic_heat(state.metabolism)` → calls DEBtool_J auxiliary theory
8. `update_water_balance!(state, ...)` → cumulative water bookkeeping
9. `update_reproductive_state!(state, photoperiod, ...)` → photoperiod coupling

#### Life stage management (`src/lifecycle/`)
```julia
struct LifeStageMap
    stages::Dict{AbstractTransition, LifeStageParameters}
end

struct LifeStageParameters
    can_thermoregulate::Bool
    depth_override::Union{Nothing, Float64}  # pupa underground
    behavior_override::Union{Nothing, OrganismTraits}
    parameter_overrides::NamedTuple
end
```

Dispatch on stage determines which BiophysicalBehaviour solver runs (or is skipped for eggs/pupae).

#### Metabolic state → behaviour bridge (`src/metabolism/signals.jl`)
The only place in the codebase that knows about both DEBtool_J state variables and BiophysicalBehaviour signal types:

```julia
extract_signals(deb_state::DEBState, par) -> NTuple{N, AbstractMetabolicSignal}
```

Maps `deb_state.E / (par.E_m * deb_state.L^3)` to a `HungerSignal`, water balance to `DehydrationSignal`, `deb_state.E_R > par.E_Rp` to `ReproductiveSignal`.

#### Photoperiod and reproductive phenology (`src/phenology/`)
Port of NicheMapR's `PHOTOPERIOD.f` / `BREED.f`. Given latitude, day-of-year, and organism's photoperiod threshold, determines whether the reproduction buffer is being routed to the batch buffer. Returns a boolean that modifies the DEB E_R → batch buffer routing.

```julia
photoperiod_active(lat, doy, thresh_hours) -> Bool
```

#### Clutch dispensing (`src/reproduction/`)
Watches the batch buffer (accumulated E_R above the breed threshold). When it exceeds the cost of one clutch, triggers egg/neonate production. For ovoviviparity, spawns a nested embryo DEB simulation with temperature set to mother's body temperature.

#### Ovoviviparity coupling (`src/reproduction/ovoviviparity.jl`)
The most structurally interesting piece. Runs a second DEBtool_J simulation where:
- The `InteractiveEnvironment` temperature callback reads `state.T_body` of the mother
- Food availability is set by the mother's E_R flux (resource provisioning)
- The embryo simulation runs embedded within the mother's time loop

This requires `InteractiveEnvironment` in DEBtool_J to support a function callback rather than pre-computed arrays.

#### Static metabolic model (`src/metabolism/static.jl`)
An `AbstractAnimalMetabolism` implementation using BiologicalScaling.jl allometric equations instead of DEB ODEs. Enables a `NullDEB` path for users who just want heat budget + thermoregulation without a full life cycle model.

#### Thermal performance integration (`src/longevity/`, `src/phenology/`)
Convert body temperature time series to:
- Activity hours per day (already computed in the time loop)
- Thermal performance index (integral of TPC over T_body distribution)
- Survival probability from TDT model
Uses ThermalPhysiology.jl dispatch.

---

## Key Design Patterns

### Multiple dispatch as the extensibility axis
Every swappable component is a type. Adding a new metabolic model, behavioural strategy, or life stage variant means defining a new concrete type and implementing the relevant interface methods — no if-else chains, no flags.

### No upward dependencies
DEBtool_J does not depend on HeatExchange or BiophysicalBehaviour. BiophysicalBehaviour does not depend on DEBtool_J. AnimalMapper depends on all of them but is the only place that knows about their interaction. This keeps the supporting packages independently testable and usable.

### State as a plain NamedTuple / ComponentArray
Following existing DEBtool_J patterns, simulation state should be a `ComponentArray` (or at minimum a NamedTuple) so it is compatible with SciML's ODE solvers, can be autodiff'd through, and is easy to index by name. Avoid mutable structs for state — prefer functional update (`@set` from Setfield.jl, already used in BiophysicalBehaviour).

### Weak dependency for DEBtool_J
Per the architecture doc, DEBtool_J should be a `weakdep` extension of AnimalMapper — not a hard dependency. The `AnimalProblem` struct accepts any `AbstractAnimalMetabolism`. When DEBtool_J is loaded, the extension file defines the concrete DEBtool_J path. This keeps the static/allometric path usable without installing DEBtool_J.

### Type-stable time loop
The time loop should be fully type-stable. The `LifeStageMap` lookup at each step must be resolved at compile time (or via a `Val` trick for the finite set of stages). Avoid `Any` in the state struct.

### Output as a columnar table
`AnimalSolution` should be a column-per-output lazy structure (e.g. backed by a `StructArray` or a simple `NamedTuple` of vectors), compatible with DataFrames and Rasters.jl for downstream spatial analysis.

---

## Critical Files to Create / Modify

| File | Package | Action |
|---|---|---|
| `src/animals/auxiliary.jl` | DEBtool_J | **New** — auxiliary theory outputs incl. heat production |
| `src/animals/stomach.jl` | DEBtool_J | **New** — stomach state variable and feeding dynamics |
| `src/animals/starvation.jl` | DEBtool_J | **New** — starvation rule dispatch variants |
| `src/animals/aging.jl` | DEBtool_J | **New** — aging/damage state variable |
| `src/simulation/environment.jl` | DEBtool_J | **Extend** — uncomment and complete `InteractiveEnvironment` |
| `src/signals.jl` | BiophysicalBehaviour | **New** — abstract metabolic signal types |
| `src/ectotherm/ectothermy.jl` | BiophysicalBehaviour | **Extend** — accept metabolic signals in `thermoregulate` |
| `src/problem.jl` | AnimalMapper | **New** — `AnimalProblem`, `AnimalSolution`, abstract interfaces |
| `src/simulation/timestep.jl` | AnimalMapper | **New** — `step!` dispatch and time loop engine |
| `src/lifecycle/stages.jl` | AnimalMapper | **New** — `LifeStageMap` and stage-specific parameter switching |
| `src/metabolism/deb_bridge.jl` | AnimalMapper | **New** — DEBtool_J weak extension, `extract_signals`, `food_availability` |
| `src/metabolism/static.jl` | AnimalMapper | **New** — allometric/static metabolism path via BiologicalScaling |
| `src/phenology/photoperiod.jl` | AnimalMapper | **New** — photoperiod calculation and reproductive trigger |
| `src/reproduction/clutch.jl` | AnimalMapper | **New** — batch buffer management and clutch dispensing |
| `src/reproduction/ovoviviparity.jl` | AnimalMapper | **New** — nested embryo simulation with maternal temperature |
| `src/water/balance.jl` | AnimalMapper | **New** — cumulative water budget bookkeeping |
| `src/longevity/thermal_performance.jl` | AnimalMapper | **New** — TPC / TDT integration via ThermalPhysiology.jl |

---

## Verification Plan

1. **DEBtool_J auxiliary outputs**: Compute `auxiliary_state` for a constant-temperature, constant-food trajectory; verify heat production integrates to the correct proportion of metabolic flux (DEB dissipation equation).

2. **Static heat budget loop**: Run `AnimalProblem` with `StaticMetabolism` (no DEB) over a synthetic hourly microclimate time series; verify body temperature, activity hours, and water loss are sensible and match BiophysicalBehaviour standalone output.

3. **DEB integration round-trip**: Run `AnimalProblem` with a `std` mode `DEBAnimal`; confirm metabolic heat from `auxiliary_state` flows correctly into `HeatExchange`, and that body temperature feeds back into the DEB ODE via `InteractiveEnvironment`.

4. **Life stage switching**: Run a holometabolous insect lifecycle; verify the pupa stage forces the animal underground with no thermoregulation, and the imago stage resumes surface thermoregulation.

5. **Ovoviviparity**: Run a viviparous female over a short time series; confirm embryo body temperature equals mother's body temperature, and that embryo DEB state advances at the correct thermal rate.

6. **Comparison with NicheMapR**: Run AnimalMapper with a well-parameterised species against NicheMapR ectotherm.R output for the same location/year; expect close (not exact) agreement, with deviations explainable by model differences.
