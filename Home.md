# Welcome to the Kanban API 🤙

## Basic Information

### Base URL
The base URL for all requests is: **[https://kanban.proj.meonc.studio/api](https://kanban.proj.meonc.studio/api)**   
All requests must be submitted to the above address.

### Standard
The API follows the standard of **[Microsoft REST API Guidelines](https://github.com/microsoft/api-guidelines/)**.   

### Notice for developer
According to Microsoft REST API Guidelines, Section 6 Rule 1 "Ignore rule", it states:
> For loosely coupled clients where the exact shape of the data is not known before the call, if the server returns something the client wasn't expecting, the client MUST safely ignore it.   
> Some services MAY add fields to responses without changing versions numbers. Services that do so MUST make this clear in their documentation and clients MUST ignore unknown fields.