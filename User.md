# User

## Access user information
`GET` **[/user](https://kanban.proj.meonc.studio/api/user)**   

### Return value
`200` **OK**
```
{
   "username":"cloudy",
   "id":"1", // user id
   "sessid":"38urp69asi5qhsco0btcv6ilu0", // PHPSESSID, session id
   "authenticated":true,
   "existing":true
}
```
`401` **Unauthorized**
```
```

## User sign-In

`POST` **[/user/signin](https://kanban.proj.meonc.studio/api/user/signin)**    

### Return Value
`200` **OK**
```
```
`403` **Incorrect User**
```
```