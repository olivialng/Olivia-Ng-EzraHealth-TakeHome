# Incident Summary

## Overview

| Field | Value |
|---|---|
| **Title** | Create Task Sending 500 Error |
| **Date** | 2026-05-11 |
| **Severity** | High |

---

# Impact

## Who/What Was Impacted
Customers using the task tracker application were intermittently unable to create new tasks.

## Symptoms Observed
- Task creation intermittently failed with HTTP 500 Internal Server Error responses
- Newly created tasks did not consistently appear in the UI
- Failures occurred unpredictably, making the issue difficult to reproduce consistently

---

# Detection

## How We Learned About the Issue
The issue was identified through customer reports describing intermittent failures while creating tasks.

---

# Timeline (UTC)

| Time | Event |
|---|---|
| HH:MM | Received reports of intermittent HTTP 500 errors when creating tasks |
| HH:MM | Reviewed application logs and identified `DateTime.Parse` failures |
| HH:MM | Traced failures to `X-Client-Timestamp` request header handling in `TaskEndpoints.cs` |
| HH:MM | Added validation checks to prevent invalid timestamp parsing from triggering unhandled exceptions |
| HH:MM | Determined that `main.js` intermittently sent an empty string for `X-Client-Timestamp` |
| HH:MM | Updated backend to generate timestamps server-side instead of relying on client-provided timestamps |
| HH:MM | Verified successful task creation and confirmed HTTP 500 errors no longer occurred |

---

# Root Cause

The `Create Task` endpoint attempted to parse the `X-Client-Timestamp` request header using `DateTime.Parse` without validating whether the header contained a valid timestamp value.

The frontend application (`main.js`) intermittently sent the header with an empty string due to randomized `includeHeader` behavior in the JavaScript client.

When the backend attempted to parse the empty string, a parsing exception was thrown, resulting in an unhandled HTTP 500 Internal Server Error.

The issue appeared intermittent because the invalid header was only included in a subset of requests.

---

# Mitigation / Resolution

## Immediate Mitigation
Added defensive validation around timestamp parsing in the POST handler to prevent malformed client input from triggering unhandled exceptions.

## Final Fix
- Updated the backend to generate the `createdAt` timestamp using server-side UTC time
- Removed dependency on optional client-provided timestamps
- Removed obsolete logging related to the `HasTimestamp` check

## Benefits of the Fix
- Prevents malformed client input from causing server-side failures
- Improves timestamp reliability and consistency
- Simplifies future timezone handling and datetime normalization

---

# Verification

## Reproduction Steps

1. Install the .NET SDK
2. Run the application:
   ```bash
   dotnet run
   ```

3. Attempt to create tasks using any pre-populated user ID
4. Click **Add**
5. If the error does not immediately occur, continue creating tasks until an intermittent HTTP 500 error appears

## Fix Validation Steps

### In `main.js`
Remove lines 59–66.

### In `TaskEndpoints.cs`
Delete:
```csharp
var hasTimestamp = !string.IsNullOrWhiteSpace(clientTimestamp);
```

Add:
```csharp
var createdAt = DateTime.UtcNow;

if (DateTime.TryParse(clientTimestamp, out var parsed))
{
    createdAt = parsed;
}
```

Update logging statement:
```csharp
logger.LogInformation(
    "CreateTask request UserId={UserId} Title={Title} length={Length}",
    req?.UserId ?? "(null)",
    req?.Title ?? "(null)",
    clientTimestamp?.Length ?? 0);
```

### Verification
1. Re-run the application:
   ```bash
   dotnet run
   ```

2. Attempt to create multiple tasks
3. Confirm:
   - Task creation succeeds consistently
   - Tasks appear correctly in the UI
   - HTTP 500 errors no longer appear in application logs

---

# Follow-Ups / Action Items

- [ ] Add automated API tests covering missing and malformed request headers
- [ ] Add timezone support so tasks are not always displayed in UTC
- [ ] Improve frontend validation around optional request headers
- [ ] Add centralized exception handling for request parsing failures
