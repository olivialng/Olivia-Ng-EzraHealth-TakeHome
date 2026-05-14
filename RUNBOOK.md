# Runbook — SupportEngineerChallenge

> Update this file as part of the exercise.

---

# Service Overview

| Field | Value |
|---|---|
| **Service** | SupportEngineerChallenge.Api |
| **Purpose** | Minimal task tracker (create + list tasks) |
| **Data Store** | SQLite (`app.db` in the API working directory) |

---

# Common Commands

## Run Locally
```bash
cd src/SupportEngineerChallenge.Api
dotnet run
```

## Run Tests
```bash
dotnet test
```

---

# Key Endpoints

- `GET /api/tasks?userId={id}&limit={n}`
- `POST /api/tasks`

---

# Using Log Artifacts

## Create-task 500
Inspect `artifacts/sample_api_log.txt` (or production logs).

Look for the `CreateTask request` line:
- `X-Client-Timestamp present=False`
- `length=0`

These indicate a missing or invalid header.

The stack trace shows:
```text
FormatException at DateTime.Parse
```

---

## Slow List
Look for `ListTasks completed` log lines with high `elapsedMs` values (example: `artifacts/sample_slow_list_log.txt`).

Correlate:
- `userId`
- `limit`

with slow requests.

---

# Troubleshooting Checklist

---

## “Create task fails with 500”

### Initial Checks
- Check API logs in console
- Verify request payload and headers
- Look for unhandled exceptions in `POST /api/tasks`

> CHECK INCIDENT SUMMARY.MD FOR FULL INCIDENT REPORT

---

## “Tasks list is slow”

### Initial Checks
- Confirm dataset size (seed can be large)
- Inspect how the list endpoint fetches and filters data
- Review query patterns and database usage

### Root Cause
The backend (`TaskEndpoint.cs`) was loading all tasks from the database before filtering by `UserId` and limiting results to the top 50.

This caused:
- unnecessary database reads
- additional processing overhead
- degraded performance as task volume increased

### Fix

#### OLD
```csharp
var all = await db.Tasks.AsNoTracking().ToListAsync();

var filtered = all
    .Where(t => t.UserId == userId)
    .OrderByDescending(t => t.CreatedAt)
    .Take(Math.Clamp(limit ?? 50, 1, 200))
    .ToList();
```

#### NEW
```csharp
var filtered = await db.Tasks
    .AsNoTracking()
    .Where(t => t.UserId == userId)
    .OrderByDescending(t => t.CreatedAt)
    .Take(Math.Clamp(limit ?? 50, 1, 200))
    .ToListAsync();
```

Updated the query to filter by `userId` and return only the required 50 tasks instead of loading the entire database before filtering.

### Performance Verification

#### Before Optimization
```text
ListTasks completed userId=user-001 limit=50 count=50 elapsedMs=373
```

#### After Optimization
```text
ListTasks completed userId=user-001 limit=50 count=50 elapsedMs=121
```

This optimization improved page load performance for users with larger task datasets.

### Repro Steps
1. Run application using:
   ```bash
   dotnet run
   ```

2. Check the `elapsedMs` values in terminal logs

3. Apply query optimization fix in `TaskEndpoint.cs` (lines 17–23)

4. Restart application using:
   ```bash
   dotnet run
   ```

5. Compare updated `elapsedMs` values to verify performance improvements

---

## “Duplicates / wrong order after refresh”

### Initial Checks
- Compare API response vs UI rendering
- Check UI state update logic during refresh
- Verify how the list is merged and ordered

---

# DUPLICATES

## Root Cause
Frontend state management logic appended fetched tasks to the existing task list during every page refresh.

### Fix

#### OLD
```javascript
state.tasks = state.tasks.concat(items)
```

#### NEW
```javascript
state.tasks = items
```

Because the `/api/tasks` endpoint already returns the current list of tasks, concatenating responses caused duplicate entries to accumulate in the UI after each refresh.

Replacing the state ensures:
- UI accurately reflects server state
- duplicate tasks do not accumulate across refreshes

### Repro Steps
1. Run application using:
   ```bash
   dotnet run
   ```

2. Refresh page repeatedly and observe duplicate tasks accumulating

3. Apply state assignment fix in `main.js` (line 46)

4. Refresh again and confirm duplicates no longer appear

---

# INCORRECT ORDERING

## Root Cause
Tasks were being sorted using string comparisons of the `createdAt` field.

### Fix

#### OLD
```javascript
state.tasks = items.sort((a, b) =>
    String(a.createdAt).localeCompare(String(b.createdAt)))
```

#### NEW
```javascript
state.tasks = items.sort(
    (a, b) => new Date(b.createdAt) - new Date(a.createdAt))
```

String-based sorting can produce inconsistent ordering depending on:
- formatting
- timezone representation
- non-standard timestamp formats

Updated sorting logic now compares actual `Date` values.

Converting timestamps to `Date` objects allows numeric timestamp comparisons instead of lexicographical string comparisons.

Benefits:
- correct chronological ordering
- more reliable timestamp handling
- reduced dependency on string formatting consistency

A better long-term solution would be to perform ordering on the backend query itself and have the frontend render the already-sorted list.

### Repro Steps
1. Run application using:
   ```bash
   dotnet run
   ```

2. Refresh page repeatedly and observe inconsistent ordering

3. Apply sorting fix in `main.js` (line 47)

4. Refresh again and confirm tasks display in the correct order

---

# Verification Steps

- Create tasks from UI and via Swagger
- Refresh tasks repeatedly and confirm:
  - no duplicates
  - correct ordering
- Validate list endpoint returns only requested user’s tasks

---

# Rollback / Mitigation Ideas

- Roll back to last known good version
- Temporarily disable problematic client behavior (feature flag / UI change)
- Add guardrails:
  - input validation
  - error handling
  - protection against unhandled exceptions
