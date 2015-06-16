Users can be anyone or anything.

- [Field guide](https://github.com/KasonChan/play-chat-api/wiki/Rooms#field-guide)
- [Get your rooms](https://github.com/KasonChan/play-chat-api/wiki/Rooms#get-your-rooms)
- [Get user rooms](https://github.com/KasonChan/play-chat-api/wiki/Rooms#get-user-rooms)
- [Get all public rooms](https://github.com/KasonChan/play-chat-api/wiki/Rooms#get-all-public-rooms)
- [Create](https://github.com/KasonChan/play-chat-api/wiki/Rooms#create)
- [Edit](https://github.com/KasonChan/play-chat-api/wiki/Rooms#edit)

#### Field guide ####

Field           | Type          | Description
----------------|---------------|--------------
`login`         | `String`      | The user-defined login, handle, or alias that this room identifies themselves with.<br/> _Nullable_.<br/> Valid length range: **0** - **50**.<br/> Example: ```"login": "playchatroom"```
`avatar_url`    | `String`      | A HTTP-based URL pointing to the room’s avatar image.<br/> _Nullable_.<br/> Example: ```"avatar_url": ""```
`users`         | `Seq[String]` | Sequence of current room users, limited to **100** users.<br/> Example: ```"users": "["a", "playchatapi"]"```
`privacy`       | `String`     | Privacy setting.<br/> Valid values: `public`, `private`.<br/> Default to `private`.<br/> Example: ```"privacy": "public"```
`created_at`    | `Long`        | The system datetime that the room was created on PlayChat.<br/> Example: ```"created_at": 1432441527583```
`updated_at`    | `Long`        | The system datetime that the room was updated on PlayChat.<br/> Example: ``` "updated_at": 1432441527583```

#### Get your rooms ####

Get all rooms for the authenticated user

> You must pass [authentication information](https://github.com/KasonChan/play-chat-api/wiki/Authentication-Methods) with your request.

##### Request #####

###### Route ######

```
GET /user/rooms
```

##### Response #####

###### Status ######

```
200 OK
```

###### Body ######

```
[ {
  "login": "",
  "avatar_url": "",
  "users": [
    "a",
    "playchat"
  ],
  "privacy": "private",
  "created_at": 1432441527585,
  "updated_at": 1432441527585
} ]
```

#### Get user rooms ####

Get all public rooms for the specified user

##### Request #####

###### Route ######

```
GET /users/:username/rooms
```

##### Response #####

###### Status ######

```
200 OK
```

###### Body ######

```
[ {
  "login": "PlayChatRoom",
  "avatar_url": "",
  "users": [
    "a",
    "playchat"
  ],
  "privacy": "public",
  "created_at": 1432441527585,
  "updated_at": 1432441527599
} ]
```

#### Get all public rooms ####

Get all public rooms in the order of they were created

##### Request #####

###### Route ######

```
GET /rooms
```

##### Response #####

###### Status ######

```
200 OK
```

###### Body ######

```
[ {
  "login": "PlayChatRoom",
  "avatar_url": "",
  "users": [
    "a",  
    "playchat"
  ],
  "privacy": "public",
  "created_at": 1432441527585,
  "updated_at": 1432441527599
} ]
```

#### Create ####

Create a new room for the authenticated user

> You must pass [authentication information](https://github.com/KasonChan/play-chat-api/wiki/Authentication-Methods) with your request.

##### Request #####

###### Route ######

```
POST /user/rooms
```

###### Body ######

```
{
  "login": "playchatroom",
  "users": [
    "a", 
    "playchat"
  ]
}
```

##### Response #####

###### Status ######

```
201 Created
```

###### Body ######

```
{
  "login": "",
  "avatar_url": "",
  "users": [
    "a",
    "playchat"
  ],
  "privacy": "private",
  "created_at": 1432441527585,
  "updated_at": 1432441527585
}
```

#### Edit ####

Update the room information

> You must pass [authentication information](https://github.com/KasonChan/play-chat-api/wiki/Authentication-Methods) with your request.

##### Parameters #####

Field           | Type          | Description
----------------|---------------|--------------
`login`         | `String`      | The user-defined login, handle, or alias that this room identifies themselves with.<br/> _Optional_.<br/> Valid length range: **0** - **50**.<br/> Example: ```"login": "playchatroom"```
`privacy`       | `String`      | Privacy setting.<br/> _Optional_.<br/> Valid values: `public`, `private`.<br/> Default to `private`.<br/> Example: ```"privacy": "public"```

##### Request #####

###### Route ######

```
PUT /user/room
```

###### Body ######

```
{
  "login": "playchatroom",
  "users": [
    "a", 
    "playchat"
  ],
  "privacy": "public"
}
```

##### Response #####

###### Status ######

```
200 Ok
```

###### Body ######

```
{
  "login": "",
  "avatar_url": "",
  "users": [
    "a",
    "playchat"
  ],
  "privacy": "private",
  "created_at": 1432441527585,
  "updated_at": 1432441527585
}
```