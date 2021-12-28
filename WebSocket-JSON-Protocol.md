The QuickHub protocol is based on simple JSON messages. Use the `sendBinary()` function to send the messages. With this there are significantly less problems with different encoding.

# Communication channels

The basic principle is very similar to SocketIO. So-called virtual connections can be used to open multiple communication channels via a single WebSocket connection. 

To open a communication channel, send the following message:

```
{
    "command": "connection:register",
    "uuid": "1"
}
```
The uuid needs to be unique in the scope of this connection. 
The server confirms the successful opening of a communication channel with the following message: 

```
{
    "command": "connection:registered",
    "uuid": "1"
}
```

Now you are able to use the new channel to send messages to the server: 

```
{
    "command": "send",
    "uuid": "1",
    "payload": {
        < PAYLOAD >
    }
}
```

The server also use the same structure to answer within a specific channel. 
You can open and close channels as desired.

To close a communication channel use the following command: 

```
{
    "command": "connection:close",
    "uuid": "1"
}
```

The server will confirm with:

```
{
    "command": "connection:closed",
    "uuid": "1"
}
```

Exactly one communication channel is required per subscription. Accordingly, a message can be precisely assigned to a topic via the channel uuid. After opening a channel you can subscribe to a resource. Note: It's also possible to switch the subscribed topic within the lifetime of such a channel. However, before we can subscribe to a data resource, we need a session token to authenticate ourselves.
So let's login to receive a session token.

# Login

There are two different ways to log in. On the one hand as user with username and password and on the other hand as Device. 
In both cases, a token is returned that allows access to the data resources. 

## Login as a User
Let's use our just created channel to log in.

```
{
    "command": "send",
    "payload": {
        "command": "user:login",
        "payload": {
            "password": "password",
            "userID": "admin"
        }
    },
    "uuid": "1"
}
```
In this example we use the initial standard password to log in. 
In case of success the server will answer with the following message. In addition to the token, you will receive further information about the logged-in user.

```
{
    "command": "send",
    "payload": {
        "command": "user:login:success",
        "payload": {
            "token": "{2cf458ca-5716-4fac-a9c8-03651170bf30}",
            "tokenExpiration": 1640720923153,
            "user": {
                "eMail": "",
                "group": "",
                "lastActivity": 1640708903939,
                "userData": {
                },
                "userID": "admin",
                "userName": "",
                "userPermissions": {
                    "addUsers": true,
                    "deleteUsers": true,
                    "isAdmin": true,
                    "manageDevices": true,
                    "monitorUsers": true
                }
            }
        }
    },
    "uuid": "1"
}
```

Make sure to store the token, it will be needed for any further operations.

To logout, send the following command:
```
{
    "command": "send",
    "payload": {
        "command": "user:logout",
        "token": "<YOUR TOKEN>"
    },
    "uuid": "1"
}
```
The server will confirm with the following message:

```
{
    "command": "send",
    "payload": {
        "command": "logout:success"
    },
    "uuid": "1"
}
```