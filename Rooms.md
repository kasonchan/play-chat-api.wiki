Users can be anyone or anything.

- [Field guide](https://github.com/KasonChan/play-chat-api/wiki/Rooms#field-guide)
- [Get all rooms with the authenticated user](https://github.com/KasonChan/play-chat-api/wiki/Rooms#get-all-rooms-with-the-authenticated-user)
- [Create a new room for the authenticated user](https://github.com/KasonChan/play-chat-api/wiki/Rooms#create-a-new-room-for-the-authenticated-user)

#### Field guide ####

Field           | Type          | Description
----------------|---------------|--------------
`login`         | `String`      | The user-defined login, handle, or alias that this room identifies themselves with.<br/> Logins are unique.<br/> _Nullable_.<br/> Valid length range: **1** - **50**.<br/> Example: ```"login": "playchatapi"```
`avatar_url`    | `String`      | A HTTP-based URL pointing to the room’s avatar image.<br/> _Nullable_.<br/> Example: ```"avatar_url": ""```
`users`         | `Seq[String]` | Sequence of current room users, limited to **100** users.<br/> Example: ```"users": "["playchatapi"]"```
`privacy`       | `String`     | Privacy setting.<br/> Valid values: `public`, `private`.<br/> Default to `private`.<br/> Example: ```"privacy": "private"```
`created_at`    | `Long`        | The system datetime that the room was created on PlayChat.<br/> Example: ```"created_at": 1432441527583```
`updated_at`    | `Long`        | The system datetime that the room was updated on PlayChat.<br/> Example: ``` "updated_at": 1432441527583```

#### Get all rooms with the authenticated user ####

> You must pass [authentication information](https://github.com/KasonChan/play-chat-api/wiki/Authentication-Methods) with your request.

```
GET /user/rooms
```

##### Response #####

```
Status: 200 OK
[  {
    "login": "playchatRoom",
    "avatar_url": "",
    "users": [
      "playchat",
      "kasnchn"
    ],
    "privacy": "private",
    "created_at": 1432441527585,
    "updated_at": 1432441527585
}  ]
```

#### Create a new room for the authenticated user ####

> You must pass [authentication information](https://github.com/KasonChan/play-chat-api/wiki/Authentication-Methods) with your request.

```
POST /user/rooms
```

##### Response #####

```
Status: 201 Created
{
    "login": "PlayChatRoom",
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
