## What is Force Fetch?
To reduce the cost of query on the database for the server, the server will normally return cached data instead of fetching from the database for every single request. Sometimes the cached data are outdated, so the developers could use Force Fetch to update the cache.

## How to?
For the requests that support Force Fetch, simply add `?force` at the end of the URL.  

## Example
- Before applying Force Fetch on Kanban, the original request URL would look like:   
   - `https://server_base_domain/api/kanban`   
- By applying Force Fetch, the modified request URL would look like:   
   - `https://server_base_domain/api/kanban?force`