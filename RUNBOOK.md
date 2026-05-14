# Runbook — SupportEngineerChallenge

> Update this file as part of the exercise.

## Service overview
- **Service:** SupportEngineerChallenge.Api
- **Purpose:** Minimal task tracker (create + list tasks)
- **Data store:** SQLite (`app.db` in the API working directory)

## Common commands

**Run locally**
```bash
cd src/SupportEngineerChallenge.Api
dotnet run
```

**Run tests**
```bash
dotnet test
```

## Key endpoints
- `GET /api/tasks?userId={id}&limit={n}`
- `POST /api/tasks`

## Using log artifacts

- **Create-task 500:** Inspect `artifacts/sample_api_log.txt` (or production logs). Look for the `CreateTask request` line — `X-Client-Timestamp present=False` or `length=0` indicates missing/invalid header. The stack trace shows `FormatException` at `DateTime.Parse`.
- **Slow list:** Look for `ListTasks completed` lines with high `elapsedMs` (e.g. `artifacts/sample_slow_list_log.txt`). Correlate `userId` and `limit` with slow requests.

## Troubleshooting checklist (starter)

### “Create task fails with 500”
- Check API logs in console.
- Verify request payload and headers.
- Look for unhandled exceptions in `POST /api/tasks`.

    CHECK INCIDENT SUMMARY.MD FOR FULL INCIDENT REPORT

### “Tasks list is slow”
- Confirm dataset size (seed can be large).
- Inspect how the list endpoint fetches and filters data.
- Review query patterns and database usage.
    
    Root Cause: 
        The backend (TaskEndpoint.cs) was loading all of the tasks from the database before filtering by UserId and then limiting the results to the top 50. This was causing unnecessary database reads and additional overhead processing which was especially impactful as the task volume increased, causing slow queries.
    Fix: 
        OLD: var all = await db.Tasks.AsNoTracking().ToListAsync();
             var filtered = all
                .Where(t => t.UserId == userId)
                .OrderByDescending(t => t.CreatedAt)
                .Take(Math.Clamp(limit ?? 50, 1, 200))
                .ToList();
        NEW: var filtered = await db.Tasks
                .AsNoTracking()
                .Where(t => t.UserId == userId)
                .OrderByDescending(t => t.CreatedAt)
                .Take(Math.Clamp(limit ?? 50, 1, 200))
                .ToListAsync();
        
        Updated the query to filter by userId and return only the required 50 tasks, instead of loading the whole database and then filtering the results.
        Performance improvements were verified using application logging
        Before optimization:
            ListTasks completed userId=user-001 limit=50 count=50 elapsedMs=373
        After optimization:
            ListTasks completed userId=user-001 limit=50 count=50 elapsedMs=121
        This optimization improved page load performance for users with larger task datsets
    
    
    Repro Steps:
        - run application using dotnet run
        - Check the "elapsedMs" in the logging statements in the terminal
        - apply query optimization fix in TaskEndpoint.cs (lines 17-23) and close and reload app using dotnet run. Check the "elapsedMs" in the logging statements to see if performance has improved. 
    

### “Duplicates / wrong order after refresh”
- Compare API response vs UI rendering.
- Check the UI state update logic during refresh.
- Verify how the list is merged and ordered.

DUPLICATES:
    Root Cause: 
        Frontend state management logic was appending the fetched tasks to the existing task list on every page refresh:
    Fix: 
        OLD: state.tasks = state.tasks.concat(items)
        NEW: state.tasks = items
    
        Because /api/tasks endpoint already returns the current list of tasks, concatenating the response causes duplicate entries to accumulate in the UI after each refresh
        Replacing the state ensures that the UI accurately reflects the server state, and duplicate tasks are not accumulated across the refreshes
    Repro steps:
        - run application using dotnet run
        - refresh page repeatedly and see how the duplicate tasks accumulate in the UI
        - apply state assignment fix in main.js (line 46)
        - refresh page again and confirm that tasks no longer duplicate
    
INCORRECT ORDERING:
    Root Cause: 
        Tasks were being sorted using string comparisons of the createdAt field
    Fix:
        OLD: state.tasks = items.sort((a, b) =>
            String(a.createdAt).localeCompare(String(b.createdAt)))
        NEW: state.tasks = items.sort(
            (a, b) => new Date(b.createdAt) - new Date(a.createdAt))
        String based sorting can produce inconsistent ordering depending on formatting, timezone representation, or non standard timestamp formats. Updated the sorting logic to campare the actual Date values.
        Converting the timestamps to Date objects allows the application to perform  numeric timestamp comparisons instead of lexicographical string comparisons
        Now there is correct chronological ordering, more reliable handling of timestamps, and a reduced dependency on string formatting consistency
        A better long term solution/design would be to perform the ordering on the backend query itself and then have the frontend display and render the returned list. 
    Repro Steps:
        - run application using dotnet run
        - refresh page repeatedly and see how the tasks sometimes appear out of order in the UI
        - apply sorting fix in main.js (line 47)
        - refresh page again and confirm that tasks display in the correct order

## Verification steps (starter)
- Create tasks from UI and via Swagger.
- Refresh tasks repeatedly; confirm no duplicates and ordering is correct.
- Validate list endpoint returns only requested user's tasks.

## Rollback / mitigation ideas (starter)
- Roll back to last known good version.
- Temporarily disable problematic client behavior (feature flag / UI change).
- Add guardrails (e.g. input validation, error handling) to prevent unhandled exceptions.


