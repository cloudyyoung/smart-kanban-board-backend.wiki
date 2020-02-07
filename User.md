## Access current user's information
`POST` **[/user](https://kanban.proj.meonc.studio/api/user)**   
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
```


## Access an user's information in specific by id or username
`GET` **[/user/{id|username}](https://kanban.proj.meonc.studio/api/user/2)**   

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
```
`401` **Unauthorized**
```
```

## User sign-In

`POST` **[/user/authentication](https://kanban.proj.meonc.studio/api/user/authentication)**    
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
`403` **Failed Authentication**
```
```