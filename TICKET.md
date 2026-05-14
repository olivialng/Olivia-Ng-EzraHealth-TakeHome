# Follow-up Ticket (Fill in)

**Title:** Move task ordering logic to backend API
**Priority:** (P0/P1/P2/P3)  P1
**Owner:** Engineering team

## Description
What should be improved after the immediate incident is resolved?

The frontend currently performs client-side ordering fo task items using the createdAt field after retrieving task data from the API. 
Task ordering should be handled by the backend query layer so that the API returns tasks in descending order (most recently created first) and the front end renders the task list that the backend is returning.
Reasons for change:
    - In the current approach, since the ordering logic is handled by the client instead of the API, multiple clients could implement sorting inconsistently
    - Frontend date parsing may behave differently across environments
    - Additional client-side processing is unnecessary
    
Current frontend logic in main.js: 
    items.sort((a, b) => new Date(b.createdAt) - new Date(a.createdAt))

Proposed Change:
    Update backend task qquery to sort results by createdAt DESC before returning the response. Frontend clien should render tasks in order received from the API without additional sorting logic


## Acceptance criteria
- [ ] TaskEndpoint.cs returns tasks ordered by createdAt descending
- [ ] Ordering is handled entirely by backend query logic
- [ ] Frontend (main.js) sorting logic is removed
- [ ] API responses remain consistently ordered across refreshes
- [ ] Add/update automated test coverage to validate ordering behavior
- [ ] Verify ordering consistency for tasks with close timestamps

## Notes / context
- Relevant files:
    - TaskEndpoints.cs
    - main.js
