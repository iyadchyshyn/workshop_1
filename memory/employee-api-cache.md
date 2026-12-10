# Employee API client caches the employee list

2026-10-27 · dev-b · verified 2026-12-10

`EmployeeApiClient.GetAllAsync` returns the whole employee list (active and former employees). The cache sits behind the `EmployeeDataCache` feature flag: **on** in `appsettings.json` (Production), **off** in Development and Test.

With the flag on:

- key `employee-api:all`, lifetime `EmployeeApi:CacheExpirationMinutes` (default 60);
- a second copy under `employee-api:all:stale`, kept 12 hours. If a fetch fails and the stale copy exists, it is served with a warning in the log. With no copy at all, `GetAllAsync` throws;
- `EmployeeCacheRefresher` (hosted service) re-fetches every half lifetime, so requests rarely hit a cold fetch;
- a static semaphore stops concurrent refreshes.

With the flag off, the list is fetched once per request (the client is scoped) and there is no stale fallback, so an Employee API outage shows up on Test right away.

`GetByIdAsync` reads from the same list and returns `null` instead of throwing when nothing is available.

So in Production an outage shorter than 12 hours doesn't reach users; a longer one shows up as errors. Calling `GetAllAsync` several times in one request is cheap in both modes: don't pass an already fetched list through services just to save a call.
