## Get specific Board
`GET` **[/boards|columns|events/{node_id}](https://kanban.proj.meonc.studio/api/boards|columns|events/)**
### Return value
`200` OK
```
{
  "id": {node_id},
  "title": "{node_title}",
  "note": "{node_note}",
  "columns|events": [{child_nodes}]
}
```

`404` Not Found
```
{
  "error": {
    "code": 404,
    "message": "[Type] Not Found",
    "details": null
  }
}
```
`449` Retry With
```
{
  "error": {
    "code": 449,
    "message": "Missing Parameters",
    "details": {
      "missing": [{missing_params}]
    }
  }
}
```
`540` Service Error
```
{
  "error": {
    "code": 540,
    "message": "Service Error",
    "details": {details}
  }
}
```

## Create a new Node
`POST` **[/boards|columns|events](https://kanban.proj.meonc.studio/api/boards|columns|events/)**
```
title={title}
note={note}        // Optional
```
### Return value
`201` **Created**
```
{
  "id": "{node_id}",        // The id of new created board
  "title": "{title}",
  "note": "{note}"
}
```
`404` Not Found
```
{
  "error": {
    "code": 404,
    "message": "[Parent Type] Not Found",
    "details": null
  }
}
```
`449` Retry With
```
{
  "error": {
    "code": 449,
    "message": "Missing Parameters",
    "details": {
      "missing": [{missing_params}]
    }
  }
}
```
`540` Service Error
```
{
  "error": {
    "code": 540,
    "message": "Service Error",
    "details": {details}
  }
}
```

## Update a Node
`PATCH`|`PUT` **[/boards|columns|events/{node_id}](https://kanban.proj.meonc.studio/api/boards|columns|events/1)**
```
title={title}      // Optional
note={note}        // Optional
```
### Return value
`202` Accepted
```
{
  "id": "{node_id}",        // The id of updated board
  "title": "{title}",
  "note": "{note}"
}
```
`404` Not Found
```
{
  "error": {
    "code": 404,
    "message": "[Type] Not Found",
    "details": null
  }
}
```
`449` Retry With
```
{
  "error": {
    "code": 449,
    "message": "Missing Parameters",
    "details": {
      "missing": [{missing_params}]
    }
  }
}
```
`540` Service Error
```
{
  "error": {
    "code": 540,
    "message": "Service Error",
    "details": {details}
  }
}
```

## Delete a Node
`DELETE` **[/boards|columns|events/{node_id}](https://kanban.proj.meonc.studio/api/boards|columns|events/1)**
### Return value
`204` No Content
```
```
`404` Not Found
```
{
  "error": {
    "code": 404,
    "message": "[Type] Not Found",
    "details": null
  }
}
```
`449` Retry With
```
{
  "error": {
    "code": 449,
    "message": "Missing Parameters",
    "details": {
      "missing": [{missing_params}]
    }
  }
}
```
`540` Service Error
```
{
  "error": {
    "code": 540,
    "message": "Service Error",
    "details": {details}
  }
}
```