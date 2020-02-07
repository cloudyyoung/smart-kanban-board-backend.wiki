# User

## Access current user's information
`POST` **[/user](https://kanban.proj.meonc.studio/api/user)**   
```
username={username}
password={password}
```

### Return value
`200` **OK**
```
{
   "username":"cloudy",
   "id":"1", // user id
   "sessid":"38urp69asi5qhsco0btcv6ilu0", // PHPSESSID, session id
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
   "username":"random_guy",
   "id":"2",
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

`POST` **[/user/signin](https://kanban.proj.meonc.studio/api/user/signin)**    

### Return Value
`200` **OK** User is successfully signed in
```
```
`403` **Incorrect User**
```
```