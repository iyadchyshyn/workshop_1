# CarriedFromPromotionId means two different things

2026-10-16 · dev-a · verified 2026-12-10

`EmployeeActivityEntity.CarriedFromPromotionId` is set by two writers in `PromotionActivitiesService`:

- **Carry-over clone.** `AddCarryOverAsync` copies surplus points onto the next promotion as a new, always `Approved` row.
- **Adopted pending activity.** `AdoptOrphanedAsync` (called when a promotion is created) moves the employee's `SelfReported` activity from a finished promotion to the new one and sets the flag too, so it shows under "carried" on the promotion page (`PromotionMapper` maps `IsCarriedOver` from the flag).

What follows:

- Reads that filter `CarriedFromPromotionId == null` (the employee's own list in `EmployeeActivitiesService.GetAll`, `EmployeeActivityData.FindUserActivity`) also hide adopted activities from the employee.
- To exclude clones, check the status: clones are always `Approved` and never `SelfReported` or `Planned`. Don't block write paths on the flag; that blocks adopted activities by mistake.
- `RevertApprovalAsync` does block on the flag, so an adopted activity that was approved later can't be reverted. Ask the PO before changing it.
- `DeleteAllForPromotionsAsync` (leavers' promotions) deletes every activity in those promotions, clones and adopted ones included.

Found on 2026-10-16: a run that trusted the old "exclude carry-over clones" comments refused to change an adopted activity.
