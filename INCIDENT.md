# Incident Summary (Fill in)

**Title:**  Create Task sending 500 error
**Date:**  5/11/2026
**Severity:** High

## Impact
- Who/what was impacted?
    Customers/users of the task tracker who wanted to add a new task.
     
- Symptoms observed by customers/internal users
    Task creating intermittently failed with HTTP 500 Internal Server Error Responses
    Creating a task didn't always fail but it did not appear consistently displayed on the UI

## Detection
- How did we learn about this? (customer reports, monitoring, etc.)
    Customer reports of intermittent failures

## Timeline (UTC)
- HH:MM — Received report of intermittent 500 Internal Server Errors when adding a new task
- HH:MM — Reviewed application logs and identified DateTime.Parse failure
- HH:MM — Traced failure to X-Client-Timestamp request header handling in TaskEndpoints.cs
- HH:MM — Added check in TaskEndpoints.cs to make sure that DateTime was valid input so that an unhandled exception wouldn't be triggered.
- HH:MM — Determined that frontend (main.js) was intermittently sending an empty string for X-Client-Timestamp
- HH:MM — Implemented backend handling of DateTime creation for tasks, and removed dependency on client provided time stamps.
- HH:MM — Verified successful task creation and confirmed that 500 errors were no longer created. 

## Root cause
- What happened and why?
    The Create Task endpoint attempted to parse the X-Client-Timestamp request header using DateTime.Parse without validating whether the header contained a valid timestamp value. 
    main.js frontend was intermittently sending the header with an empty string value due to randomized includeHeader behavior in the JavaScript client. Then when the backend attempted to parse the empty string, a parsing exception was thrown resulting in an unhandled HTTP 500 Internal Server Error
    Issue was occurring intermittently because the invalid header was only sent in a subset of requests.  
    

## Mitigation / resolution
- What did we change to stop the bleeding?
- What was the final fix?
    Immediate mitigation step was to add defensive validation around timestamp parsing in the POST function to prevent invalid client input from triggering an unhandled exception
    Final mitigationi was to update the backend to own the generation of the createdAt timestamp using server side UTC time instead of relying on an optional client provided timestamp. 
    Removed obsolete logging statement related to "HasTimestamp" check. 
    Improved reliability of timestamps because it prevents malformed client input from causing server side failures, and allows for ease of changing time zones and other DateTime manipulations that can be handled by the server. 

## Verification
- How did we verify the fix worked?

Repro Steps:
    - Download .NET SDK
    - Run application using dotnet run
    - Try to add new task for any pre populated user id
    - Click add
    - Should throw a 500 error but if it doesn't keep trying to add tasks and it will happen after a few tries. 
    - Remove lines 59 - 66 in main.js
    - In TaskEndpoint.cs delete line 36:
        var hasTimestamp = !string.IsNullOrWhiteSpace(clientTimestamp);
        
    - In TaskEnpoint.cs line 36 add this code:
        var createdAt = DateTime.UtcNow;
        if (DateTime.TryParse(clientTimestamp, out var parsed))
        {
            createdAt = parsed;
        }
    - Update logging statement to remove "hasTimestamp":
        logger.LogInformation(
                "CreateTask request UserId={UserId} Title={Title} length={Length}",
                req?.UserId ?? "(null)", req?.Title ?? "(null)", clientTimestamp?.Length ?? 0);
    - rerun application using dotnet run
    - now try to add new tasks, and confirm that tasks addition should occur consistently and successfully.
    - Confirm HTTP 500 errors no longer occurred in logs and in UI

## Follow-ups / action items
- [ ] Add more automated API tests to cover missing and malformed request headers
- [ ] Allow for different timezones, so tasks don't appear in UTC time
