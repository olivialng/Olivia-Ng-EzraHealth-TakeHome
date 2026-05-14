# Follow-up Ticket (Fill In)

---

# Overview

| Field | Value |
|---|---|
| **Title** | Move task ordering logic to backend API |
| **Priority** | P1 |
| **Owner** | Engineering Team |

---

# Description

The frontend currently performs client-side ordering of task items using the `createdAt` field after retrieving task data from the API.

Task ordering should instead be handled by the backend query layer so that the API returns tasks in descending order (most recently created first), and the frontend simply renders the task list returned by the backend.

## Reasons for Change

- In the current approach, ordering logic is handled by the client instead of the API, allowing multiple clients to potentially implement sorting inconsistently
- Frontend date parsing may behave differently across environments
- Additional client-side processing is unnecessary

---

## Current Frontend Logic (`main.js`)

```javascript
items.sort((a, b) => new Date(b.createdAt) - new Date(a.createdAt))
```

---

## Proposed Change

Update backend task query to sort results by `createdAt DESC` before returning the response.

The frontend client should render tasks in the order received from the API without additional sorting logic.

---

# Acceptance Criteria

- [ ] `TaskEndpoints.cs` returns tasks ordered by `createdAt` descending
- [ ] Ordering is handled entirely by backend query logic
- [ ] Frontend (`main.js`) sorting logic is removed
- [ ] API responses remain consistently ordered across refreshes
- [ ] Add/update automated test coverage to validate ordering behavior
- [ ] Verify ordering consistency for tasks with close timestamps

---

# Notes / Context

## Relevant Files
- `TaskEndpoints.cs`
- `main.js`
