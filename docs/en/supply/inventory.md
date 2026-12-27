# Inventory levels

Inventory levels determine where items belong, how they reach the Bot's hands and when to arrange them. [Stock requirements](./stock) express quantities. The material ledger owns item obligations and reservations.

Excavation, construction, collection and crafting use the shared readiness entry point. Callers declare the next batch, working space and authorized sources; inventory owns arrangement, packing, box replenishment and admitted turnover. Excavation depots retain final-cargo receipts and cancellation recovery, while shared readiness decides receiving capacity. Final delivery and retrievable L3 storage retain distinct custody. Ordinary BEST_EFFORT excavation without a declared depot does not make a distant box trip merely to obtain four empty slots.

## Four levels

| Level | Purpose | Default main-inventory quota |
| --- | --- | --- |
| L0 | Reserved tools, rockets and food, plus temporary working slots | 12 slots |
| L1 | Directly usable items for the current task | 8 slots |
| L2 | Owned transport shulker boxes and their contents | 16 slots |
| L3 | Workstations or external containers explicitly assigned to the execution | Container capacity |

Quotas define permitted slots. Transport requirements determine how many boxes occupy L2. Armor uses separate head, chest, leg and foot slots; the chest slot holds elytra. Ender inventory retains the `ENDER` identifier with an `UNSUPPORTED` observation.

## Default L0 layout

These are internal main-inventory indices; the hotbar is 0–8.

| Index | Purpose | Capacity |
| --- | --- | --- |
| 0 | Sword | 1 item |
| 1 | Pickaxe | 1 item |
| 2 | Axe | 1 item |
| 3 | Shovel | 1 item |
| 4 | Hoe | 1 item |
| 5, 6, 9 | Propulsion rockets | 3 stacks, normally 192 rockets |
| 10, 11 | Allowed food | 2 stacks, using the chosen food's stack limit |
| 7, 8 | Working slots | Empty after arrangement |

L1 uses 12–19 and L2 uses 20–35. Native actions temporarily use the offhand; arrangement returns its items to the main inventory.

Slot purposes are fixed. Tool tags, the food whitelist and stock-level configuration determine eligible items and quantities. `layoutReady` describes slot admission; requirement `balance` fields report resource sufficiency.

Food and rockets admitted to L0 must be available for consumption. Cargo reserved by the task stays in L1 or L2. Turnover moves any L0 quantity above the available allowance back to L1, preserving task cargo and routine supplies as separate obligations.

### Consuming an operation's own allocation

Native container placement and deposits apply shared slot, component and ownership protection by default. An operation supplies its declaration owner when consuming its own allocation: workstation installation and stocking may reduce that allocation while other owners' direct stock, tools and borrowed custody remain protected. Callers cannot disable the protection contract or maintain a separate first-box scan. Box procurement uses the same consumable availability: two installation boxes do not fulfill the demand for a third excavation depot box.


## Shared inventory relocation

Arrangement, working-slot selection, offhand swaps and Elytra equipment use `InventoryController` to compare actual stock before and after relocation through one `StockRequirements.permitsRelocation` contract. Both sides retain foreign component, location and weighted minima. Arrangement transfers only the permitted excess when a whole stack cannot move. Internal relocation preserves quantity and ledger purposes without recording consumption or acquisition.

Unpacking is also a location transition. Shared box execution compares the original observation with the complete receiving plan, preserving foreign L2 minima before mutation. It cannot unpack protected stock and then lower its floor using the changed observation. Compatible extra stock is omitted when only the exact batch is permitted. Business batch preparation forwards its explicit owners through `EnsureInventoryReadyFlow.withConsumingOwners(Set<UUID>)`.

Moving a rocket stack to the offhand and using one rocket have separate checks. Only use decreases stock and settles TRAVEL. TOOL or cargo reservations permit legal internal relocation; explicit business owners authorize their own declarations while preserving all others.

## Shared consumption preparation

Ordinary construction calls `Flow.prepareInventoryConsumption(item, minimum, consumingOwners, server, tick)` for its next native effect, usually one item. Shared `PrepareInventoryConsumptionFlow` owns eligible quantity selection, admitted L2 unpacking, working-slot selection and cancellation cleanup. The parent calls `finishInventoryConsumptionPreparation` before geometry checks, then revalidates actual stance and reach. Recheck `selectedConsumptionLimit` before mutation; busy menu or inventory custody is unavailable.

`consumingMaterialOwner(UUID)` explicitly authorizes a business declaration. Consumer UUID and explicit business-owner grants are distinct from trace ancestry, target coordinates and inherited source access. A parent with no relevant declaration needs no invented exemption.

`InventoryController.consumptionLimits` combines components, weighted L0/L1/L2 minimums, roles and ledger reservations. Eating and propulsion authorize FOOD/FIREWORKS roles; ordinary material consumption does not. Role permission still retains foreign minimums. Nutrition protection preserves whole items according to actual per-item nutrition. Exact `creditedPurpose`/`creditedReservation` may credit only this consumer's existing reservation for that purpose, never arbitrary TOOL or delivery stock.

After verifying native debits and returned products, submit the exact delta with `confirmConsumption(removed, returned)`: one placed block removes one item and returns none. It neither rescans inventory nor releases claims. Existing reserve/settle consumers keep their receipt contract without double accounting. Packing/unpacking relocate conserved quantities/components, creating no consumption or procurement receipt. Native contract gates verify consumption and relocation rules; complete field acceptance is separate.

## Selecting an item

`SelectInventorySlotAction` calls `InventoryController.selectForUse`.

1. Verify the source stack, components, count and current menu.
2. Select an existing hotbar source directly.
3. Exchange a source elsewhere in the main inventory into a hotbar working slot, preferring an empty working slot.
4. Verify the held item and exchange receipt.
5. Use the item through native placement, eating or mining.

When both working slots are occupied, the exchange moves the previous working stack to the source slot intact. Component-identical stacks still exchange whole stacks. The next safe-boundary arrangement restores their placement and clears working slots.

## Readiness and turnover

`EnsureInventoryReadyFlow` accepts a loose batch demand or required empty slots and advances arrangement, packing, unpacking and authorized L3 turnover.

When loose cargo cannot fit into transport boxes, readiness also checks actual receiving space in reserved L0 slots. Eligible, consumable packed stock already owned by the Bot can move into that space through the same unpacking transaction, freeing box capacity before packing and restoring working slots. This is carried-tier turnover, not extra procurement or a change to supply watermarks. Installation and delivery boxes, task reservations and distinct components remain protected. If all admissible roles and transport capacity are full, readiness still refuses; an unused L2 main-inventory slot is not loose-cargo capacity.

Packing first projects consolidation of matching item and component fragments inside owned transport boxes, then checks whether the complete loose batch fits. All 27 slots being occupied does not necessarily mean the box is full. Planning leaves the carried box unchanged; consolidation and insertion commit together in the existing placed-box transaction. Different names or other components do not merge, and installation or delivery boxes remain excluded. Cancellation before box return retains the outstanding box obligation; a completed transfer does not prove the box was recovered.

Construction declares the direct quantity needed for its active batch; the inventory system decides which surplus can be packed, without a separate construction material-category blacklist. With 128 white concrete and a direct claim of 64, the other 64 may be boxed to free space. A direct claim of 128 retains all of it loose and still refuses insufficient capacity. Tools, routine supplies, installation containers and task cargo retain their shared requirement and custody protections.

```java
new EnsureInventoryReadyFlow(bot,
    Map.of(Identifier.parse("minecraft:sand"), 64L));

new EnsureInventoryReadyFlow(bot, 2, parentId)
    .withInventorySupplyAccess(new InventorySupplyAccess(mode, sources, routes))
    .withIncomingStock(Map.of(Identifier.parse("minecraft:sand"), 2048L));
```

The first request exposes owned stock for direct use, from carried inventory or ledger-recorded L3 storage. [Container acquisition](./containers) and [crafting](./crafting) acquire stock that the Bot does not yet own. The second request frees working space and prepares capacity for 2,048 incoming sand. Empty boxes are acquired through the supplied source lookup and the same container-acquisition flow.

After acquiring transport boxes away from the caller, the default `RESTORE_ORIGIN` contract uses `TravelToFlow` to return to the calling area before resuming the paused operation. Position-independent travel preparation can declare `CONTINUE_AT_SOURCE`: readiness still settles capacity and layout, then hands off at the actual position. Currently only initial fuel-capacity preparation selects this continuation; its finishing readiness retains the default return contract. The same inventory owner executes both contracts, preserving acquisition receipts, box custody, failure and cancellation cleanup. Bounded observed transport time contributes to the parent budget.

`InventorySupplyAccess` registers the ability to locate and acquire transport boxes without adding a capacity requirement. Additional packing headroom defaults to zero. Readiness subtracts empty L1 slots and merge capacity, then uses declared incoming quantities and existing L2 capacity to calculate missing transport boxes. Registering sources alone does not trigger a box trip when there is no incoming stock or it fits in L1.

The root execution declares supply authority, including execution mode, source lookup and permitted routes. Descendants inherit it through their execution scope; insufficient capacity does not authorize switching to an Atlas locator. A restricted entry explicitly masks inheritance. Access borrows the locator without owning it and adds no capacity demand. Crafting, construction and acquisition use the same readiness entry rather than forwarding box-acquisition callbacks.

Direct protection is evaluated against actual slots, components and intersecting claims. Different names or components sharing an item ID cannot satisfy each other's protected quantities. Installation boxes preferentially remain in legal L1 slots, and transport-box classification converges after slot rearrangement. Packing uses actual merge capacity in existing boxes before requesting external supply.

Tasks that need extra capacity for later mining drops can explicitly call `.withPackingHeadroom(27)`. This requests 27 empty internal slots across owned transport boxes, evaluated together with incoming capacity by the inventory system. It does not require one completely empty box and is separate from the 1,728-rocket stock threshold. Boxes awaiting workstation installation, borrowed boxes and delivery boxes provide no transport capacity. Without a source locator, readiness uses carried capacity and authorized L3 storage; it gains no permission to visit arbitrary containers. Internal box capacity and main-inventory slots are checked separately: unused L2 main-inventory slots cannot directly hold loose materials.

Packing and unpacking select a safe working position, which may move the Bot. Readiness reports inventory state; before continuing construction, the parent uses shared navigation to reach its required stance again. Declare an active loose batch through a [direct material requirement](./stock#direct-materials-for-the-active-operation) when nested turnover must retain it.

```mermaid
flowchart TD
    A[Parent declares batch or empty slots] --> B[Parent settles menus and active item use]
    B --> C[Restore L0 and transport boxes; clear working slots]
    C --> D{Layout, space and loose batch ready?}
    D -->|Yes| E[Resume parent]
    D -->|No| F{Loose stock eligible for safe packing?}
    F -->|Yes| G[Pack L1 into owned L2 transport boxes]
    F -->|No| H{Needed carried stock can be unpacked?}
    H -->|Yes| I[Place, unpack and recover; prepare L1 or L0]
    H -->|No| O{Owned packed stock fits free reserved slots?}
    O -->|Yes| P[Use shared unpacking to promote into L0]
    P --> C
    O -->|No| J{Empty-box lookup supplied?}
    J -->|Yes| K[Acquire owned transport boxes through shared supply]
    K --> C
    J -->|No| L{Authorized L3 space available?}
    L -->|Yes| M[Store owned items in L3; retain purposes]
    L -->|No| N[Report stock or capacity deficit]
    M --> C
    G --> C
    I --> C
```

Each native operation verifies quantities, components, menu identity and box recovery. Turnover has a bounded operation budget and reports a specific failure when it cannot satisfy the request.

Readiness material quantities are minima. For owned transport boxes, the shared exchange planner first fits every required minimum, then fills spare capacity in already occupied receiving stacks with matching components. This preference consumes no additional slot and triggers no extra packing or procurement; capacity pressure retains the smallest fitting portion. An already ready request does not unpack again. Acquisition and delivery keep their explicit quantity contracts, and named or otherwise mismatched components cannot replace required materials.

## Working position for carried boxes

`AccessShulkerStagingFlow` selects a position for placing and recovering a transport box. The placement cell and the cell above remain empty, with a supported 3×3 drop landing area below. Nearby chunks must be loaded, and portal clearance and entity occupancy checks must pass.

The current task also remembers its most recently validated staging position. If nearby discovery fails, it searches around that position in the same dimension and uses the existing navigation flow to return. Loaded terrain, support, entity occupancy and interaction rays are checked again. This routing hint does not authorize external inventory transfers and is cleared when the task ends or changes.

When the current stance supports the operation, unpacking starts there. Otherwise, the discovered safe stance guides shared navigation and flight landing discovery; navigation can also reach another valid working position in the search area. Arrival rechecks the actual stance, interaction ray and placement space before unpacking. A Bot on a narrow wall can use nearby safe ground or a registered work area, then shared consumption preparation returns to its original consumption position and the business caller revalidates the construction stance.

Flight to a working position uses directly available rockets; an unopened box cannot fund its own approach. If loose fuel is insufficient before takeoff, the Bot is landed and child cleanup has settled, staging keeps the discovered safe position and replans once through existing ground/water navigation. A missing route remains a failure. This does not open boxes in flight or relax safety checks. The parent continues its next batch after menu, box recovery and inventory receipts are settled.

## Item obligations

Inventory levels and obligations are separate. Tools, borrowed items, delivery cargo and boxes awaiting installation retain their responsibilities. Owned transport boxes provide L2 packing capacity. Borrowed boxes and whole-box delivery items remain protected task items.

Ordinary mining output can move from L1 to L2 and then through authorized transport to L3. The task declares external locations. Moving an item preserves ledger claims, components and quantities.

Crafting ingredients can also be packed into transport boxes while retaining their claims. Crafting recovery uses the same readiness entry to prepare the next batch, bounded by one stack per ingredient and the remaining number of crafts. That batch stays loose during turnover. Unrelated personal items can be packed into owned transport boxes to free space, preserving their quantities and components.

`.inTaskSlots()` prepares the requested batch in L1 while retaining L0 items of the same type. For example, steak delivery keeps the reserved L0 food and promotes the task's steak from carried boxes or L3 into L1. `.withPackedCargo(predicate)` packs eligible stock beyond the current direct-use reservations into owned transport boxes.

`EnsureInventoryReadyFlow.nextOutgoingBatch(bot, remaining, predicate, parentId)` prepares an L1 output batch for delivery or excavation storage. An authorized batch already in L1 may discharge through the existing quantity and component verified transfer before unrelated slot restoration. The outgoing operation itself frees the required space. Boxed stock still uses shared unpacking. This result means the output batch is ready; the inventory query may still report `layoutReady: false`. Ordinary incoming stock, direct use and the command's `taskSlots: true` retain full layout readiness. An output target does not automatically become authorized L3 storage or a material source.

Preparation and actual outgoing moves share quantity limits calculated from the source slot, components and declared location. Direct material requirements measured in `items` retain their minimum within the declared L0/L1 levels; keeping the same item only in L2 does not satisfy them. An L1-only requirement cannot use L0 stock. Overlapping requirements each retain their own minimum, so the same stock may satisfy both without adding the minima together. Stock already below its minimum is not reduced further by this output.

`InventoryController.outgoingAvailable(predicate)` reports what can move immediately from eligible L1 source slots. `outgoingRetained(predicate)` reports genuinely protected loose stock. Ordinary cargo temporarily in a workspace or misplaced slot remains L1 cargo that needs arranging; its position does not create another reservation. `TransferItemsFlow` applies the shared quantity limits to player-inventory output by default. Delivery, excavation storage and L3 deposits need no protection switch. Limits are recalculated before every actual move and retry. Unmoved quantities remain in the request and confirmed transfer receipts.

The material ledger retains tool ownership while permitting authorized final cargo delivery and settlement. A workstation uses `consumingStockOwner(uuid())` to authorize consumption of its own stock declarations when depositing prepared materials. Other owners' declarations remain protected; target coordinates do not grant this permission. These direct item-count limits do not replace food nutrition or total firework replenishment watermarks.

A task declares borrowed turnover sources through `InventorySupplyAccess(mode, sources, routes)`. Child Flows inherit this access during execution; bare readiness does not acquire Atlas authorization. An explicit `withoutInventorySupplyAccess()` restriction applies to the whole subtree and cannot be redeclared by descendants. The source creator closes its locator. The root `ResourceMaintenance` session owns cumulative budgets; see [shared maintenance](./maintenance#capacity-and-context).

Packing selection retains the eligibility predicate and exact components while trying candidates against each owned transport box. An item that cannot fit does not hide later candidates, and a failed partial merge simulation is discarded. Plans compare the actual source slots they would release. A box with all 27 slots occupied may still have matching component merge capacity.

```text
/ltv Worker enqueue EnsureInventoryReadyFlow {"demand":[{"item":"minecraft:sand","count":64}],"emptySlots":2,"taskSlots":true}
/ltv Worker inventory
/ltv schema EnsureInventoryReadyFlow
```

The entry returns a task ID. `demand` specifies an owned direct-use batch; `incoming` specifies capacity for the next acquisition. Both accept lists of item IDs and counts. `packingHeadroomSlots` defaults to 0; set it to 27 to request one box of additional internal capacity, bounded by the configured L2 quota. `taskSlots` defaults to `false`; enabling it prepares the batch in L1. `emptySlots` defaults to 2 and `mode` to `REAL`; use `SOURCE_PRESERVING_DEBUG` for source-preserving acquisition. Missing empty transport boxes use Atlas lookup and the shared item acquisition workflow.

## Nested turnover and mining checks

A mining approach or alignment child may replenish fuel and temporarily place an owned transport box. The suspended mining parent lets that transaction finish its transfer and box recovery before rechecking demolition surroundings. It must not interrupt the transaction merely because its newly placed box is protected infrastructure.

`MiningTarget` checks admission when created. `validateMiner` and `BlockMiningSession` recheck current state, authority and protected surroundings when mining resumes and before every native mining effect. A foreign container appearing after turnover still prevents mining; owned boxes receive no protection exemption.

For a two-block plant, pending approach checks retain loaded authority and matching, complementary halves. The same mining target performs full safety checks around both affected halves, and the completion receipt requires both cells to be physically empty. Failure and cancellation retain the existing child-cleanup channel; an unreturned box remains a blocking obligation.

Domain outcomes and cleanup outcomes are retained separately. `ExecutionScope.requireCleanCleanup()` is the common handoff check for Flows and Tasks that drive child operations directly. Failed box, menu or input cleanup retains its obligation and cause, and prevents the next phase. Independent callback, child and root input errors are preserved together; a successful domain receipt does not establish a clean handoff.

`EventHandle.cleanupFailure()` exposes the separate cleanup outcome. Full state snapshots provide each task's `cleanupFailure` and the scheduler's `cleanupBlockedBy`; a root block prevents another operation from being submitted. New full snapshots declare `cleanupSchemaVersion: 1`. The test entry archives the terminal state before checking both fields and rejecting failed cleanup. Historical evidence retains its original coverage without inventing this measurement. Incomplete observations, mismatched task identities and runtimes lacking cleanup measurements cannot establish a new passing test.

## Temporary storage and delivery

Packing across ticks retains temporary ownership of the placed box. Transfers and recovery verify the dimension, Bot and original block entity. Replacing it with the same kind of shulker box does not authorize writing to or breaking the replacement. Releasing the observation token does not settle an outstanding box recovery obligation after failure or cancellation.

L3 holds the Bot's external stock. Delivery containers belong to a separate delivery system; each task can declare one or more.

| Operation | Bot ownership | Purposes and reservations | Delivered quantity |
| --- | --- | --- | --- |
| Store carried items in L3 | Unchanged | Retained | Unchanged |
| Retrieve from L3 | Unchanged; carried availability restored | Retained | Unchanged |
| Deposit in a delivery container | Decreased by confirmed delivery | Corresponding cargo reservation settled | Increased by confirmed delivery |

While a task is active, its delivery containers and both halves of double chests are excluded from material and refill sources. Delivered items leave L0–L3, while the task retains delivery receipts. Task termination releases its source exclusions.

Ordinary material delivery withdraws the required quantity while retaining owned transport boxes, their other contents and L0 reserves. A box explicitly requested by the task is handled as task cargo.

`StockRequirements.bindExternalStorage(owner, containers)` authorizes L3 storage. `EnsureInventoryReadyFlow` uses it when carried turnover lacks capacity and retrieves owned batches recorded in L3. `MoveExternalStockFlow` owns travel, container access and native transfer, settles partial receipts and returns to the departure area. Storage and retrieval are real transfers; source-preserving debug copies newly acquired source stock.

External ownership is saved with the material ledger and survives observation of carried inventory. Stored items must be physically retrieved before carried crafting, eating, flight or delivery can use them.

A task may explicitly release a claim on stored materials and reserve them again for a revised obligation. Claim release preserves the L3 location and item ownership, with delivered quantities unchanged. Physical retrieval makes released materials available for carried consumption.

## Invocation boundaries

- Declare phase materials and space when starting a task or entering a construction or crafting batch.
- Request a carried batch when the next action lacks loose stock but carried boxes hold it.
- Restore slots after placement, eating, source-box borrowing or offhand use at a safe boundary.
- Restore directly usable rockets after landing between flight legs.

The current operation first settles active flight, item use, container menus and outstanding box loans. Readiness advances child operations by tick; an operator initiates diagnostic queries.

## Inspection and configuration

```text
/ltv Worker inventory
```

The response includes `inventories.L0` through `inventories.L3`, `layout`, `layoutReady`, `activeDeliveryContainers` and active `requirements`. Each requirement includes both stock levels, physical and available quantities, reservations and deficits. Task items temporarily held in working slots count as L1 according to their actual purpose.

L3 reports count both physical halves of a double chest once, including when both aliases are registered. Loaded halves must match chest block, facing and complementary LEFT/RIGHT states; an unrelated neighbor is excluded. Unloaded claimed halves and unexpanded loot inventories remain unknown, giving a PARTIAL observation without loading chunks or generating loot. Source exclusions use a conservative protection footprint, separate from the stock count.

`inventoryReservedSlots`, `inventoryDirectSlots` and `inventoryBoxSlots` configure placement. All 36 main-inventory slots must be assigned once. At least two working slots are required, including one hotbar slot.

Total reserves and directly usable fuel have separate controls: total defaults are 1728 minimum and 3456 target; the direct preflight target is 192, with flight legs capped at 4096 blocks. See [rocket reserves](../navigation/fuel).
