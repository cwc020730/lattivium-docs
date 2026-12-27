# Execution entries

Submit JSON parameters through `enqueue` or `interrupt`. Acceptance confirms submission, not completion. Bot and world dependencies are supplied by the server. Fields and entry names are case-sensitive; coordinates are absolute. See [execution control](./task-control) and [diagnostic commands](./commands).

```text
/lattivium Worker enqueue DelayTask {"ticks":20}
/ltv schema
/ltv schema DelayTask
```

An **executable** is an operation with a lifecycle: Task, Flow or Action. Entries declared for independent execution have commands. JSON is the common parameter format; entries with positional syntax list it alongside their parameters.

## [Flow](./flows)

- [AccessContainerFlow](./flows#accesscontainerflow): Approach and open a container.
- [AcquireContainerItemsFlow](./flows#acquirecontaineritemsflow): Acquire an exact count from a container in the current dimension.
- [AcquireMaterialsFlow](./flows#acquirematerialsflow): Acquire a material demand into carried inventory through the shared Atlas, production and inventory workflows. Optional returnTo requires arrival after acquisition; no delivery or construction is performed.
- [ApproachAreaFlow](./flows#approachareaflow): Travel toward an area using a flight policy.
- [AtlasProductionPreviewTask](./flows#atlasproductionpreviewtask): Preview material production without collecting or crafting items.
- [AtlasSupplyTask](./flows#atlassupplytask): Plan, acquire, craft and deliver materials using Atlas stock observations.
- [BuildPerimeterSandWallFlow](./flows#buildperimetersandwallflow): Mine each water-wall column into the original seabed, settle real sand around a 6-, 12-, 16- or 32-block inner square, and return to the starting deck. Wall height is at most 96 blocks. The Bot begins on the supported dry startDeck with sand, tools and underwater survival supplies.
- [BuildSchematicFlow](./flows#buildschematicflow): Build a schematic at an origin in the current dimension. prepareSite explicitly authorizes bounded terrain clearance and platform preparation inside its box; omitted preparation preserves the original schematic-only authority. allowTemporaryIsolation separately authorizes a temporary one-cell side ring for shallow water; permanent floor handoff precedes its removal. allowTemporaryAccess separately authorizes recoverable temporary access supports planned from the building geometry, with material supplied for the selected plan, only in dry, non-building AIR cells; temporaryAccessArea explicitly selects their placement box, otherwise the original blueprint box applies. This never expands clearing or permanent targets. Optional maxActiveTicks is a total owned-active-tick allowance, preserved across task restart. By default, separately timed supply loading, material acquisition and travel to site do not consume the plan's construction allowance. portalIgnitionArea separately authorizes the original six-cell X-axis portal effect after frame construction and temporary cleanup, using one real flint-and-steel input; this new intent is not checkpointable. With prepareSite, optional world grant sites/operator/material-source.json permits exposed one-for-one harvest on shortage (BuildSchematicFlow only). Set layered=true in that grant to follow supported, non-falling blocks of the same type downward inside it, exposing each before mining. ordinaryDrops=true additionally permits mining stone or deepslate for its cobbled form.
- [BuildSchematicTask](./flows#buildschematictask): Build a schematic with persistent task identity and confirmed-boundary normal-stop continuation.
- [ClearAndSettleWaterColumnFlow](./flows#clearandsettlewatercolumnflow): Clear one declared flooded column, return to its supported dry deck, settle sand into every declared Y, then reach finalDeck (defaults to deck). Navigation owns the routes. Height is at most 96 blocks; the Bot carries sand, tools and native underwater survival supplies.
- [DelayTask](./flows#delaytask): Wait for a bounded number of game ticks.
- [ElytraFlightFlow](./flows#elytraflightflow): Fly toward a position using carried equipment and rockets.
- [EnsureInventoryReadyFlow](./flows#ensureinventoryreadyflow): Prepare an owned direct-use batch, restore inventory levels and free working slots. taskSlots keeps the batch in L1 alongside L0 reserves; incoming declares the next acquisition's capacity. packingHeadroomSlots explicitly reserves future packing capacity in owned transport boxes, default zero. Missing transport boxes use the shared Atlas source lookup and acquisition workflow.
- [ExcavateAreaFlow](./flows#excavateareaflow): Clear an inclusive area and store drops in outside depots; optional seal depots supply liquid containment blocks.
- [ExcavateLayeredAreaFlow](./flows#excavatelayeredareaflow): Clear a prepared sealed volume from top to bottom. Replace liquids within each layer before mining it, and retain depot and abandoned-drop receipts across layers. The egress lies inside the bottom layer; depots are loaded existing shulker boxes outside the volume, whose native plain contents are snapshotted and preserved, while additionalDepots are supported free positions for carried or autonomously acquired empty boxes. At least one storage position is required. mode controls shared supply execution; sponge-grid drainage requires declared furnace and furnaceFeet positions.
- [ExcavateSiteTask](./flows#excavatesitetask): Excavate a 16x16 site five blocks below surfaceOrigin.y, with an outside workstation and scaffold shaft. Survey water before work; raise the workstation deck one block when its floor meets water. foundationDepth authorizes support below that deck. Build and verify each layer entrance before clearing that layer.
- [FireworkReserveFlow](./flows#fireworkreserveflow): Prepare carried rocket reserves for a horizontal distance, including carried shulker contents.
- [FireworkUseFlow](./flows#fireworkuseflow): Use one carried rocket.
- [JumpAction](./flows#jumpaction): Press jump once.
- [LocalNavigationFlow](./flows#localnavigationflow): Navigate to a position in the Bot's current dimension.
- [LookAction](./flows#lookaction): Look at a world position.
- [MineBlockFlow](./flows#mineblockflow): Mine one block under construction safety and drop rules.
- [MouseAction](./flows#mouseaction): Apply a mouse button input.
- [MoveAction](./flows#moveaction): Hold directional input for a fixed number of ticks; does not find a path.
- [OpenContainerFlow](./flows#opencontainerflow): Approach and open a container (legacy command name).
- [PortalJourneyFlow](./flows#portaljourneyflow): Traverse the specified portal route and clear the exit; target is a route-selection hint.
- [PrepareAndExcavatePerimeterFlow](./flows#prepareandexcavateperimeterflow): Build a four-sided sand perimeter, dry scaffold shaft, road and workstation; then fill liquids and excavate the inner square layer by layer before returning to the workstation. sealBottom authorizes permanent isolation directly below the excavation; autonomousSupplies maintains layer materials and acquires extra empty depot boxes through shared supply flows.
- [PreparePerimeterInfrastructureFlow](./flows#prepareperimeterinfrastructureflow): Build a sand perimeter around a 6-, 12-, 16- or 32-block inner square, isolate and convert one west-edge sand column into a dry scaffold shaft, then build a permanent concrete road and outside workstation. Wall height is at most 96 blocks. The Bot carries construction supplies; interior excavation has a separate entry.
- [PreparePlatformTask](./flows#prepareplatformtask): Clear above min.y and build a platform. foundationDepth=1 authorizes one layer below the floor for water landing or floor-plant footing, with separate material and placement receipts.
- [PrepareSiteInfrastructureTask](./flows#preparesiteinfrastructuretask): Within explicitly admitted chunk coordinates, survey and freeze one liquid-free edge shaft, a permanent one-wide road and an air-volume workstation. Build the facilities and verify a native station-to-shaft-bottom round trip. No local manifest files or implicit chunk expansion are used.
- [PrepareWorkstationFlow](./flows#prepareworkstationflow): Prepare a workstation outside an excavation area and stock its containers. foundationDepth=1 additionally authorizes a single layer of water-landing or floor-plant foundations below the floor.
- [ResumeExcavateSiteTask](./flows#resumeexcavatesitetask): Resume a site excavation checkpoint or verify an already completed site. Partial workstation and scaffold assembly require reconciliation.
- [ResumeExcavation](./flows#resumeexcavation): Resume excavation from a saved task UUID in this world.
- [ResumeLayeredExcavation](./flows#resumelayeredexcavation): Continue a cancelled standalone layered task from its active Area checkpoint. Unsettled supply, surface clearance and bottom isolation require reconciliation.
- [ResumePerimeterExcavation](./flows#resumeperimeterexcavation): Continue the original whole perimeter task after cancellation during excavation. Retains infrastructure, acquisition and production history; refuses unsettled obligations.
- [SelectHotbarAction](./flows#selecthotbaraction): Select a zero-based hotbar slot.
- [TransferItemsFlow](./flows#transferitemsflow): Transfer an exact item count through the currently open menu.
- [TravelToFlow](./flows#traveltoflow): Travel to destination feet in any dimension using Atlas portal routes and local navigation.
- [UseFlow](./flows#useflow): Approach and naturally right-click a block.
