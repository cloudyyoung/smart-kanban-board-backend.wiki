## Create a new Board

`POST` **[/boards](https://kanban.proj.meonc.studio/api/boards/)**
```
title={title}
note={note}        // Optional
```
### Return value
`200` **OK**
```
{
  "id": "{board_id}",        // The id of new created board
  "user_id": "{user_id}",    // The user id
  "title": "{title}",
  "note": "{note}"
}
```
`406` Lack of Param
```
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
❗Notice: If error occured, it will fail silently and return 200.

## Delete a Board
`DELETE` **[/boards/{board_id}](https://kanban.proj.meonc.studio/api/boards/1)**
### Return value
`200` OK
```
```
❗Notice: If error occured, it will fail silently and return 200.