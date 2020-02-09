## Get all Board
`GET` **[/boards](https://kanban.proj.meonc.studio/api/boards/)**
### Force Fetch
This request will fetch all Column of all Board.
### Return value
`200` OK
```
{
  "boards": [{array_of_boards}]
}
```

## Get specific Board
`GET` **[/boards/{board_id}](https://kanban.proj.meonc.studio/api/boards/)**
### Force Fetch
This request will fetch the Column of the specified Board.
### Return value
`200` OK
```
{
  "id": {board_id},
  "user_id": {user_id},
  "title": "{board_title}",
  "note": "{board_note}",
  "columns": [{columns}]
}
```


## Create a new Board
`POST` **[/boards](https://kanban.proj.meonc.studio/api/boards/)**
```
title={title}
note={note}        // Optional
```
### Return value
`201` **Created**
```
{
  "id": "{board_id}",        // The id of new created board
  "user_id": "{user_id}",    // The user id
  "title": "{title}",
  "note": "{note}"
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

## Update a Board
`PATCH` **[/boards/{board_id}](https://kanban.proj.meonc.studio/api/boards/1)**
```
title={title}      // Optional
note={note}        // Optional
```
### Return value
`200` OK
```
{
  "id": "{board_id}",        // The id of updated board
  "user_id": "{user_id}",    // The user id
  "title": "{title}",
  "note": "{note}"
}
```
`406` Not Acceptable
```
{
  "error": {
    "code": 403,
    "message": "Could Not Find Board",
    "details": null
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

## Delete a Board
`DELETE` **[/boards/{board_id}](https://kanban.proj.meonc.studio/api/boards/1)**
### Return value
`204` No Content
```
```
`406` Not Acceptable
```
{
  "error": {
    "code": 403,
    "message": "Could Not Find Board",
    "details": null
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