## Access current User's information
`POST` **[/users/me](https://kanban.proj.meonc.studio/api/users/me)**   
### Return value
`200` **OK**
```
{
   "username":"{username}",
   "id":{id}, // user id
   "sessid":"{user_sessid}", // PHPSESSID, session id
   "authenticated":true, // if this user is signed in, as current session
   "existing":true
}
```
`401` **Unauthorized** When no user is signed in as current session
```
{
  "error": {
    "code": 401,
    "message": "Unauthorized",
    "details": null
  }
}
```


## Access an User's information in specific by id or username
`GET` **[/users/{id|username}](https://kanban.proj.meonc.studio/api/users/2)**   

### Return value
`200` **OK**
```
{
   "username":"{username}",
   "id":{id},
   "sessid":"", // ignore
   "authenticated":false, // ignore
   "existing":true
}
```
`404` **Not Found** No user is found by query
```
{
  "error": {
    "code": 404,
    "message": "No Matching User",
    "details": null
  }
}
```
`401` **Unauthorized**
```
{
  "error": {
    "code": 401,
    "message": "Unauthorized",
    "details": null
  }
}
```

## User sign-In

`PUT` **[/users/authentication](https://kanban.proj.meonc.studio/api/users/authentication)**    
```
username={username}
password={password}
```

### Return Value
`200` **OK** User is successfully signed in
```
{
   "username":"{username}",
   "id":{id},
   "sessid":"", // ignore
   "authenticated":false, // ignore
   "existing":true
}
```
`403` **Forbidden**
```
{
  "error": {
    "code": 403,
    "message": "Failed Authentication",
    "details": null
  }
}
```

## User Sign-up
`POST` **[/users/](https://kanban.proj.meonc.studio/api/users/)**    

```
username={username}
password={password}
security_question={security_question}
security_answer={security_answer}
```
### Return Value
`204` **Created** User is successfully signed up
```
```

`412` **Precondition Fail**
```
{
  "error": {
    "code": 412,
    "message": "{Reason}",
    "details": null
  }
}
```
