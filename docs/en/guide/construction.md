# Construction

For a first build, start with the [3×3 pad](./start) or [clear two dirt blocks and build](../construction/schematic). Neither example requires a shaft or workstation.

Construction combines site layout, infrastructure, clearing and schematic building. The workstation stores materials, the shaft provides vertical access, and the access road connects them.

![Site section showing the shaft, permanent access road, workstation and planned clearing volume](/construction/site-section-en.svg)

## Stages

| Stage | Result | Responsibility |
| --- | --- | --- |
| [Layout and survey](../construction/planning) | Frozen shaft, workstation and buildable route | Check material budgets and mutation boundaries |
| [Construction supplies](../construction/supplies) | Materials and carrying capacity | Autonomous acquisition reuses shared collection and crafting |
| [Shaft](../construction/shaft) | Scaffold column with a stable base and usable exits | Verify actual ascent and descent |
| [Access road](../construction/road) | Permanent connection to the workstation | Place each segment and check body clearance |
| [Workstation](../construction/workstation) | Floor, storage and walking space | Extend the platform from the road |
| [Site clearing](../construction/clearing) | Cleared volume and accounted excavation products | Work by layer and manage storage and fluids |
| [Schematic building](../construction/schematic) | Verified target block states | Read a schematic and use supported building operations |

## Availability

Area clearing and schematic building have their own [execution entries](../reference/flows). Site preparation uses the shaft, access road, workstation and platform components.

`PreparePerimeterInfrastructureFlow` excavates the four sides of a square work area and fills them as a sand perimeter. It then builds an isolated scaffold shaft in one wall, a permanent white-concrete road and a workstation outside the work area. `PrepareAndExcavatePerimeterFlow` joins these facilities with layered interior clearing in one execution. `PrepareSiteInfrastructureTask` can also plan a shaft, road and workstation for a dry site.

Both perimeter entries build from scratch by default. Explicit `reuseSandWall=true` first checks the entire sand ring at the requested heights and its dry supporting foundations, then skips only the wall construction and its sand demand. The inner and outer shaft caps, scaffolding, road, workstation and interior clearing must still complete. This option does not restore a partial wall or an existing shaft/workstation. `stagingAreas` can provide known box-access positions as routing hints; the shared inventory flow still checks placement and interaction. Development continuation is recorded separately from full autonomous acceptance starting with the initial kit.

## Combined construction sequence

```text
Survey and material demand
  -> Acquire supplies and return to the start (when autonomous acquisition is enabled)
  -> Excavate the perimeter and fill each column with sand
  -> Convert the isolated shaft center to scaffolding
  -> Build the access road and workstation
  -> Verify round-trip access and organize inventory headroom
  -> From the top: drain or replace liquids -> excavate the layer -> verify dry air
  -> Repeat through the bottom layer
  -> Return to the workstation and verify the cleared volume and retained facilities
```

Each phase has a concrete completion condition. Infrastructure checks physical blocks and actual access. Clearing checks air and liquid state for every layer. Final verification checks both facilities and the Bot's return position. See [construction supplies](../construction/supplies) and [supply and crafting](./supply) for acquisition, construction and delivery ownership.

## Execution layers

Use `/ltv schema` to find registered entries. Names may end in Task, Flow or Action; submit them with the same `enqueue` command. Higher-level tasks supply internal construction components with the selected layout and runtime dependencies.

Existing components include `PrepareScaffoldAccessFlow`, `PreparePlatformFlow`, `PrepareWorkstationFlow` and `BuildBlockFlow`. The stage pages describe their roles. Independently executable types and parameters are listed under [execution entries](../reference/executables).
