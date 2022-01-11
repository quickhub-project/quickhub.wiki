The QuickHub protocol is based on simple JSON messages. 

# Communication channels

The basic principle is very similar to SocketIO. So-called virtual connections can be used to open multiple communication channels via a single WebSocket connection. 

To open a communication channel, send the following message:

```json
{
    "command": "connection:register",
    "uuid": "1"
}
```
The uuid needs to be unique in the scope of this connection. 
The server confirms the successful opening of a communication channel with the following message: 

```json
{
    "command": "connection:registered",
    "uuid": "1"
}
```

Now you are able to use the new channel to send messages to the server: 

```json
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

```json
{
    "command": "connection:close",
    "uuid": "1"
}
```

The server will confirm with:

```json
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

If you want to log in as a human being, for example because you want to implement a client, then you're right here.
The authentication of users works via username and password. User logins allow multiple independent sessions at the same time, because a user can be logged in on different devices. 

## Login

Let's use our just created channel to log in.

```json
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

```json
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

## Token Expiration

Make sure to store the token, it will be needed for any further operations. Note that tokens from user sessions can expire, depending on the server configuration. The token is automatically renewed each time it is used.Once the expiration time has elapsed, the user is logged out and all channels to data resources are disconnected. However, the WebSocket connection itself remains intact.

`tokenExpiration` specifies how long it takes for a token to expire after it was last used. The default are 20 minutes.

To avoid session timeouts, make sure to call ```user:extendsession``` periodically. 

```json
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

A legitimate use case for automatic session renewal would be, for example, a checkout view that must always be available. Or in general situations where a login by re-entering a password is explicitly undesirable.

## Logout

To logout, send the following command:
```json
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

```json
{
    "command": "send",
    "payload": {
        "command": "logout:success"
    },
    "uuid": "1"
}
```


# Resources 

The following example JSON messages always take place in the context of a separate communication channel, as already mentioned in the first section. So don't be confused that the outer `send` command will be ommited from here on.

After opening a new channel, we send the attach command. You can attach to three kind of data resources:
 - Synchronized lists
 - Synchronized objects (key value pairs)

The descriptor is a string and describes to which resource you want to connect concretely. It is a kind of unique identifier which selects the underlying data source. QuickHub comes with two endpoints that implicitly create the resource when they are used for the first time. The data will be automatically persisted on the file system on the server side. The corresponding descriptor always starts with `home/...` or `public/...`.

In addition to the endpoints provided by QuickHub, additional endpoints can be added via plugins. An example of this is 2log.io, which provides application-specific data endpoints via various plugins.

## Error Codes

In case something goes wrong there are a number of error codes used by both the list and the object resource.
They are included whenever a command returns with `<command>:failed`. 


| errorcode  |  name |  description |
|---|---|---|
| -1 | PERMISSION_DENIED | You don't have the permissions to do what you tried to do. |
| -2 |UNKNOWN_ITEM | You tried to access or modify an item that doesn't exist. |
| -3 | INVALID_PARAMETERS | There is something wrong with the parameters. Maybe you missed an expected parameter or you tried to access an index that doesn't exist. |
| -4 | STORAGE_ERROR | Something has failed in the backend. The attached storage wasn't able to persist the data. |
| -5 | UNKNOWN_ERROR | Something went somewhere wrong... ;)|


## Lists

To attach your channel to a list, send the following command:

```json
{
   "command":"synclist:attach",
   "payload":{
      "descriptor":"public/2log-people"
   },
   "token":"{d6c5c2b1-f0e8-4bda-a8c3-2df8a152e711}"
}
```
When it fails, you will receive something like..
```json
{
   "command":"synclist:attach:fail",
   "errorstring":"Something really bad happened"
}
```
In case of success, the server responds with `{"command": "synclist:attach:success"}`.
The Second message you receive is a init message, which contains the number of items in the list.
```json
{
   "command":"synclist:init",
   "parameters":{
      "count": 3,
      "metadata":{
         "headline":"The 2log people"
      }
   }
}
```

From now on you will be notified in real time as soon as something changes on the list.

### Fetch data

Based on the item count it's up to you wether you request the whole list or just a subset. The metadata field can be used to store additional meta information about the list in form of a simple JSON object. It might be empty If you didn't put some data in it.


If you decide to fetch the whole list, just send 

```json
{
   "command":"synclist:dump",
   "token":"{d6c5c2b1-f0e8-4bda-a8c3-2df8a152e711}"
}
```

And the server will give you the whole list at once:

```json
{
   "command":"synclist:dump",
   "parameters":{
      "data":[
         {
            "data":{
               "mail":"sascha@2log.io",
               "name":"Sascha",
            },
            "uuid":"61ce3a492792a23e93583b45"
         },
         {
            "data":{
               "mail":"tim@2log.io",
               "name":"Tim"
            },
            "uuid":"61ce485a2792a23e93583b14"
         },
         {
            "data":{
               "mail":"friedemann@2log.io",
               "name":"Frime"
            },
            "uuid":"61ce3a492792a23e93583b12"
         }
      ],
      "metadata":{
         "headline":"The 2log people"
      }
   }
}
```

If you just want to query a subset of the list, you can use the following command:

```json
{
   "command":"synclist:get",
   "parameters":{
      "from":0 
      "count":42 
   }
   "token":"{d6c5c2b1-f0e8-4bda-a8c3-2df8a152e711}"
}
```

Note: If the list is empty, the server will directly send you an (empty) dump command instead of `synclist:init`.

### Modify data

If for some reason there is an asynchronicity between your local data and the data on the server (the last one is the single source of truth) the uuid helps to prevent chaos and misunderstandings. 

That's why the uuid **and** the index must be included in every edit operation.  The server then checks if uuid and index match. If not, the index is corrected or an error is returned, depending on the implementation of the endpoint. 

The following commands are available to modify lists:

| `command`  |  `parameters` |  description |
|---|---|---|
|  `synclist:append` |  `data`, the new Item in JSON format |  Appends an item at the end of the list |
|  `synclist:insertat` |  `data`, `index` | Inserts `data` at the given index |
|  `synclist:appendlist` | `data`, an JSON array of items to insert  | Appends multiple items at the end of the list  |
| `synclist:set` |  `data`, `index`, `uuid` | Replaces the item at `index` with `data` |
| `synclist:property:set` | `property`, `data`, `index`, `uuid` | Sets a single field with name `property` to `data` at the given `index` position |
| `synclist:remove` | `index`, `uuid` |  Removes the item at `index` from the list |
| `synclist:clear`  |   | Removes all items from the list |
|  `synclist:delete` |   | Deletes the list completely, including all persisted files or database entries |
| `synclist:metadata:set`| `data` | Resets the metadata object of the list | 

the server responds with either `<command>:failed` or `<command>:success`.
In case of `<command>:failed`, the server will send an `errorcode` and a human-readable `errorstring` with the parameters of the response.

The server uses exactly the same commands to publish changes to the clients. Accordingly, all commands must be implemented on the client side to keep the local list synchronized and up to date. Note that the data which comes from the server is wrapped in a JSON object which contains the uuid field again. Make sure to don't wrap things up here ;)

Example - append a item to the list 
```json
{
   "command":"synclist:append",
   "parameters":{
      "data":{
         "name":"Max",
         "surname":"Mustermann"
      }
   },
   "token":"{68c1f999-97f2-407b-969e-1e662dc49818}"
}
```

The server will respond with `{"command": "synclist:append:success"}`.
Next, it will forward the new message to all clients. 
```json
{
   "command":"synclist:append",
   "parameters":{
      "data":{
         "data":{
            "entityID":"Max",
            "entityType":"Mustermann"
         },
         "uuid":"61ce3a492792a23e93583b45"
      }
   },
   "reply":true
}
```

The reply flagt indicates again that this message refers to a request from you. All other clients receive a false here.

## Objects

The object is much simpler than the list. 

### Fetch data

To attach your channel to a object, send the following command:
```json
{
   "command":"object:attach",
   "payload":{
      "descriptor":"home/settings/statistics"
   },
   "token":"{3a0459a1-27d1-48e1-93c4-3d0fce356308}"
}
```

The server will answer with `object:attach:success` or `object:attach:failed`. In the second case, have a look at the error codes already mentioned above.

If the former is the case, you will receive a dump with all key value pairs.

```json
{
   "command":"object:dump",
   "parameters":{
      "data":{
         "key1":{
            "data":"value1",
            "lastupdate":1640897113388,
            "userid":"admin"
         },
         "key2":{
            "data":"value2",
            "lastupdate":1640897113388,
            "userid":"admin"
         }
      },
      "metadata":{
         
      }
   }
}
```

The structure of the dump of an object is analogous to that of a list. In addition to the actual payload value (data), some context information is also sent. This includes the timestamp and the user ID of the last property change.

### Modify data

There is just one simple command to set properties:
```json
{
   "command":"object:property:set",
   "parameters":{
      "data": "value2",
      "property":"key1"
   }
}
```

the same command is also used by the server to keep the object synchronized locally, whenever a property changes.


## Devices

Here is the protocol that can be used to communicate with an already registered Device. The communication does not take place directly with the device, but with a digital twin on the server side.

The server takes care of keeping states and property changes in case the addressed device is not online at the moment. Property changes are delivered as soon as the device comes back online.

### Error codes

| errorcode  |  name |  description |
|---|---|---|
| -1 | FUNCTION_NOT_EXIST | The function does not exist |  
| -2 | DEVICE_NOT_AVAILABLE | The requested device does not exist|       
| -3 | PROPERTY_NOT_EXISTS | The requested property does not exist on this device |       
| -4 | PERMISSION_DENIED | You don't have the required permissions  |     

### Attach to an device

Talking to devices is basically the same scheme. 
Send the following command to attach to your device. 

```json
{
   "command":"device:attach",
   "payload":{
      "descriptor":"address/of/device"
   }
}
```
 
The server responds with a complete overview of the device. 

```json
{
   "command":"device:dump",
   "parameters":{
      "desc":"I'm the device",
      "funcs":[
         {
            "name":"setPropertyVal"
         }
      ],
      "on":false,
      "permissions":{
         "lab.admin":true,
         "lab.canEditDevices":true
      },
      "props":[
         {
            "timestamp":115,
            "dirty":false,
            "metadata":{
               
            },
            "name":"dotResource",
            "setVal":null,
            "val":"foo/dot"
         }
      ],
      "suid":"",
      "tmp":false,
      "type":"Selfservice-Terminal",
      "uuid":"selfservice01"
   }
}
```

Description of fields contained in the device dump

| field name | type | description |
|---|---|---|
| `desc` | string |  Description / human readable name of the device  |
| `funcs` | array of objects | Contains an object for each callable function |
| `on` | bool |  Holds wether the device is currently online or offline  |
| `permissions` | object (string -> bool) | Holds the permissions that the device has. This property is optional. |
| `props` | array of objects | Holds an array of `property` objects |
| `suid` | string | Holds the short UID of the device. Normally a string of 4 characters (numbers and capital letters) to uniquely identify a device within a QuickHub instance. |
| `tmp` | bool | It is possible to attach to a device address even before this address has been assigned to a device. In this case it is a temporary handle and `tmp` is true. |
| `type` | string | Contains information about the device type. |
| `uuid` | string | The unique id of the device. |

Description of a single property object contained in the device dump

| field name | type | description |
|---|---|---|
| `timestamp` | ms since epoch | timestamp of last update received from the device |
| `dirty` | bool | indicates wether a requested property update was confirmed by the device |
| `metadata` | object | can contain custom metadata about the property (e.g. unit string, icon, description text, whatever..) |
| `name` | string | property name |
| `setVal` | depends on property | the last requested value |
| `val` | depends on property | the last sent/confirmed property value by the device |


### Set properties

To set a device property, use the following command
```json
{
   "command":"device:setproperty",
   "parameters":{
      "property":"myProperty",
      "value":"desiredValue"
   }
}
```

The server will respond with `device:setproperty:success` or `device:setproperty:failed` with one of the error codes mentioned above.

When a property change request is made, the server first sends the new `set` value to all connected clients. 
Since the device has not yet confirmed the new property value, the dirty flag is still true in the first moment.
 
```json
{
   "command":"device:prop:set",
   "parameters":{
      "myProperty":{
         "dirty":true,
         "set":"desiredValue"
      }
   }
}
```
If the device is online, the server will forward the request to the device by calling the appropriate setter for the property. According to the specification, the server must immediately confirm the new, current value.

The new confirmed value should now be received shortly afterwards.

```json
{
   "command":"device:prop:set",
   "parameters":{
      "myProperty":{
         "dirty":false,
         "real":"desiredValue",
         "timestamp":1641906083996
      }
   },
   "reply":false
}
```
Note: The confirmed value does not have to correspond to the requested value. 
Example: If a radio only supports the volume 0-9 and a request for volume 10 is received, the device can also confirm the maximum value, i.e. 9, depending on the implementation. However, the dirty flag will now be false because the device has responded to the property change request.




