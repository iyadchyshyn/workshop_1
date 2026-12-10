# Manager email recipients are found by Employee API id

2026-11-05 · dev-c, dev-a · verified 2026-12-10

The Employee API returns `managerId` and `hrManagerId`. It matches the manager's name to an employee itself and leaves the id empty when the name is ambiguous. LeoHR works with ids only (IPR-4126):

- `ManagerId` / `HrManagerId` go `EmployeeJson` → `ApiEmployee` → `EmployeeRef`.
- `EmailService` resolves the HR manager, the project manager and their managers with `IEmployeeLookup.GetByIdAsync`, which returns **active people only**. A missing id or a manager who has left means the role is unresolved.
- An unresolved role is dropped with a warning (`Email {TemplateId} for employee {EmployeeId} is sent without {Role}: no active person found`). If no To recipient is left, the send fails with `BusinessRuleError` (400).
- Namesakes: since the API leaves an ambiguous id empty, LeoHR has no "exactly one match" check of its own.
- The name lookups (`GetEmailsByFullNamesAsync`, `GetActiveByFullNameAsync`, `FindSingleEmailByName`) are removed. Names are kept only for display, filters and the promotion's `HrManager` snapshot.

Why: with name matching, a renamed manager or a namesake made emails go out without them.

Known gap: a renamed manager is still missed, because the HR spreadsheet keeps the old name. Accepted for now.
