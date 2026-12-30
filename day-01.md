# Day 1 - 30 December 2026

## API status codes I use in testing

- **200 OK** - request worked, data came back.
- **201 Created** - request worked and something new was created, like a new order. It is a success, not an error.
- **400 Bad Request** - the data I sent was wrong or missing a required field.
- **401 Unauthorized** - I am not logged in, or my token is missing/expired.
- **403 Forbidden** - I am logged in but I do not have permission for this.
- **404 Not Found** - the address (endpoint) is wrong, or that record does not exist.
- **500 Internal Server Error** - the server crashed. This is a bug to report with proof.

### Simple trick
2xx = success, 4xx = my mistake in the request, 5xx = server mistake.

Tomorrow: test case components.
