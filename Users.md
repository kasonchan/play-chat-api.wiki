Users can be anyone or anything.

- [Field guide](https://github.com/KasonChan/play-chat-api/wiki/Users#field-guide)
- [Get a single user](https://github.com/KasonChan/play-chat-api/wiki/Users#get-a-single-user)
- [Get the authenticated user](https://github.com/KasonChan/play-chat-api/wiki/Users#get-the-authenticated-user)
- [Get all users](https://github.com/KasonChan/play-chat-api/wiki/Users#get-all-users)
- [Update the authenticated user](https://github.com/KasonChan/play-chat-api/wiki/Users#update-the-authenticated-user)

#### Field guide ####

Field           | Type        | Description
----------------|-------------|--------------
`login`         | `String`    | The user-defined login, handle, or alias that this user identifies themselves with.<br/> Logins are unique.<br/> Valid length range: **1** - **50**.<br/> Example: ```"login": "playchat"```
`avatar_url`    | `String`    | A HTTP-based URL pointing to the user’s avatar image.<br/> _Nullable_. <br/> Default to `""`.<br/> Example: ```"avatar_url": ""```
`type`          | `String`    | Identifies the user is admin or normal user.<br/> Default to `user`.<br/> Example: ```"type": "admin"```
`email`         | `String`    | The email that this user identifies themselves with.<br/> Emails are unique.<br/> Valid format: `([a-zA-Z0-9._]+)@([a-zA-Z0-9._]+)(\.)([a-zA-Z0-9]+)`.<br/> Example: ```"email": "playchat@playchat.com"```
`location`      | `String`    | The user-defined location for this account’s profile. Not necessarily a location nor parseable.<br/> _Nullable_.<br/> Valid length range: **0** - **100**.<br/> Example: ```"location": "playchat"```
`password`      | `String`    | The used-defined password.<br/> Valid length range: **8** - **50**.<br/> Example: ```"password": "HelloPlayChatters"```
`confirmed`     | `Boolean`   | When true, indicates that the user has confirmed creating the login.<br/> Default to `false`.<br/> Example: ```"confirmed": true```
`created_at`    | `Long`      | The system datetime that the user account was created on PlayChat.<br/> Example: ```"created_at": 1432441527583```
`updated_at`    | `Long`      | The system datetime that the user account was updated on PlayChat.<br/> Example: ```"updated_at": 1432441527583```


#### Get a single user ####

##### Request #####

###### Route ######

```
GET /users/:username
```

##### Response #####

###### Status ######

```
200 OK
```

###### Body ######

```
{
  "login": "playchat",
  "avatar_url": "",
  "type": "user",
  "email": "playchat@playchat.com",
  "location": "", 
  "confirmed": true, 
  "created_at": 1432441527583,
  "updated_at": 1432441527583
}
```

#### Get the authenticated user ####

> You must pass [authentication information](https://github.com/KasonChan/play-chat-api/wiki/Authentication-Methods) with your request.

##### Request #####

###### Route ######

```
GET /user
```

##### Response #####

###### Status ######

```
200 OK
```

###### Body ######

```
{
  "login": "playchat",
  "avatar_url": "",
  "type": "user",
  "email": "playchat@playchat.com",
  "location": "", 
  "confirmed": true, 
  "created_at": 1432441527583,
  "updated_at": 1432441527583
}
```

#### Get all users ####

##### Request #####

###### Route ######

```
GET /users
```

##### Response #####

###### Status ######

```
200 OK
```
###### Body ######

```
[ {
  "login" : "playchat",
  "avatar_url" : "",
  "type" : "admin",
  "email" : "playchat@playchat.com",
  "location" : "",
  "confirmed" : true,
  "created_at" : 1432441527583,
  "updated_at" : 1432441527583
} ]
```

#### Update the authenticated user ####

> You must pass [authentication information](https://github.com/KasonChan/play-chat-api/wiki/Authentication-Methods) with your request.

##### Parameters #####

Field           | Type        | Description
----------------|-------------|--------------
`location`      | `String`    | The user-defined location for this account’s profile. Not necessarily a location nor parseable.<br/> _Nullable_.<br/> Valid length range: **0** - **100**.<br/> Example: ```"location": "playchat"```

##### Request #####

###### Route ######

```
PUT /user
```

###### Body ######

```
{
  "location": "playchat"
}
```

##### Response #####

###### Status ######

```
200 OK
```

###### Body ######

```
{
  "login": "playchat",
  "avatar_url": "",
  "type": "user",
  "email": "playchat@playchat.com",
  "location": "playchat", 
  "confirmed": true, 
  "created_at": 1432441527583,
  "updated_at": 1432441527583
}
```