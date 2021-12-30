The QuickHub protocol is based on simple JSON messages. 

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

Exactly one communication channel is required per subscription. Accordingly, a message can be precisely assigned to a topic via the channel uuid. After opening a channel you can subscribe to a resource. Note: It's also possible to switch the subscribed topic within the lifetime of such a channel. 

Since from here on all communication happens only via these channels, I will omit the outer `send` command in most places of this documentation. So don't be confused when the outer channel stuff will be missing at some points. 

However, before we can subscribe to a data resource, we need a session token to authenticate ourselves.
So let's login to receive a session token.

# Sessions

There are two different ways to open a session. On the one hand as user with username and password login and on the other hand as Device. 
In both cases, you will receive an auth token which is needed for most of the operations. 

## User sessions

If you want to log in as a human being, for example because you want to implement a client, then you're right here.
The authentication of users works via username and password. User logins allow multiple independent sessions at the same time, because a user can be logged in on different devices. 

### Login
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
            "tokenExpiration": 1200,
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

### Token Expiration

Make sure to store the token, it will be needed for any further operations. Note that tokens from user sessions can expire, depending on the server configuration. The token is automatically renewed each time it is used.Once the expiration time has elapsed, the user is logged out and all channels to data resources are disconnected. However, the WebSocket connection itself remains intact.

`tokenExpiration` specifies how long it takes for a token to expire after it was last used. The default are 20 minutes.

To avoid session timeouts, make sure to call ```user:extendsession``` periodically. 

```
{
    "command": "send",
    "payload": {
        "command": "user:extendsession",
        "token": "<YOUR TOKEN>"
    },
    "uuid": "1"
}
```
But this should only be done in exceptional situations, as automatic logout is usually desired and is a security feature. Before you automatically extend the token, ask yourself if a device session is not the better choice for your use case.

### Logout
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