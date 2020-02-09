# Welcome to the Kanban API 🤙

## Basic Information

### Base URL
The base URL for all requests is: **[https://kanban.proj.meonc.studio/api](https://kanban.proj.meonc.studio/api)**   
All requests must be submitted to the above address.

### Standard
All APIs are RESTful APIs.   
They roughly follow the standard of **[Microsoft REST API Guidelines](https://github.com/microsoft/api-guidelines/)**.   

### Notice to developer
According to Microsoft REST API Guidelines, Section 6 Rule 1 "Ignore rule", it states:
> For loosely coupled clients where the exact shape of the data is not known before the call, if the server returns something the client wasn't expecting, the client MUST safely ignore it.   
> Some services MAY add fields to responses without changing versions numbers. Services that do so MUST make this clear in their documentation and clients MUST ignore unknown fields.

## Method
There are some methods that will be allowed to send requests and they all for different scenarios:
- GET: To access an object or a list of objects
- POST: To create a new object
- PATCH: To update an object
- PUT: To replace an existing object
- DELETE: To delete an object

All methods must be applied to its specified purpose for a request.

## HTTP status code
By following REST guidelines, the HTTP status code will be used as the request status code in all requests.
Generally, for a request:
- 200: Ok or succeeds
- 201: Resource created
- 204: Processed and nothing returned
- 401: Unauthorized, need user authentication before making this request
- 403: Forbidden, the current user does not have the authority to access
- 405: Method not allowed
- 406: Not acceptable
- 500: Server error (by inappropriate coding)
- 501: Requested method is not implemented
- 540: Service error (by client request)

## Return values
The return values are all in [JSON](https://en.wikipedia.org/wiki/JSON) format if there are any.

## How to read documentation
`Request Method` **Request URL/**
#### Return value
`Status Code` **Status**
```
Here are the return values, or empty if no return value.
```

## Data structure
The following is a general structure of Board data:
```
Kanban: [
    Boards: [
        Columns: [
            Events,
            Events
        ],
        Columns: [
            Events
        ]
    ],
    Boards: [
        Columns: [
            Events,
            Events
        ]
    ],
]
```