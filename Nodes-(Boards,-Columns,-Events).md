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
    "message": "Target Not Found",
    "details": null
  }
}
```
`406` Not Acceptable
```
{
  "error": {
    "code": 406,
    "message": "Missing Params",
    "details": {
      "missing": [{missing_params}]
    }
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
    "message": "Target Not Found",
    "details": null
  }
}
```
`406` Not Acceptable
```
{
  "error": {
    "code": 406,
    "message": "Missing Params",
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
    "message": "Fail to create by database error",
    "details": {details}
  }
}
```

## Update a Node
`PATCH` **[/boards|columns|events/{node_id}](https://kanban.proj.meonc.studio/api/boards|columns|events/1)**
```
title={title}      // Optional
note={note}        // Optional
```
### Return value
`200` OK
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
    "message": "Target Not Found",
    "details": null
  }
}
```
`406` Not Acceptable
```
{
  "error": {
    "code": 406,
    "message": "Missing Params",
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
    "message": "Fail to update by database error",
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
    "message": "Target Not Found",
    "details": null
  }
}
```
`406` Not Acceptable
```
{
  "error": {
    "code": 406,
    "message": "Missing Params",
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
    "message": "Fail to delete by database error",
    "details": {details}
  }
}
```