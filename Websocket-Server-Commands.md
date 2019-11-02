The front-end interface uses a websocket connection to communicate with the back-end. This page lists all the currently implemented commands.

**This document is a WIP.**

&nbsp;

## Channel Subscribe
Subscribe to a specified channel, to permit sending and recieving messages to/from other clients on the same channel.

__Command__:
```
ch <8-digit channel name>
```
__Response on Success__:
```
Channel set to: <8-digit channel name>
```
__Response on Error__:
```
Provide a channel: numerical and 8 characters long
```

&nbsp;

## Ping
Send a ping to the back-end.

__Command__:
```
pi
```
__Response__:
```
ACK
```

&nbsp;

## Process Message Silently
Process incoming JSON data without sending an updated message to clients on the same channel.

__Command__:
```
js si <JSON Data>
```
__Response__:
```
<None>
```

&nbsp;

## Broadcast Configuration
Broadcasts the app configuration all clients on the same channel, except the sender. The configuration can be altered by providing JSON data.

__Command__:
```
js bc <Optional JSON Data>
```
__Response__:
```
<JSON Data>
```

&nbsp;

## Set/Get Configuration (without playlist)
Retrieve the app configuration without the audio track playlist.

__Command__:
```
js <Optional JS data>
```
__Response__:
```
<JSON Data>
```

&nbsp;

## Template
Desc

__Command__:
```
```
__Response on Success__:
```
```
__Response on Error__:
```
```