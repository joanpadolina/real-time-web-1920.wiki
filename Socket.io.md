# Real-time-web Socket.io

## Table of Contents
1. [Introduction](#introduction)
1. [Socket.io](#socket.io)
1. [Features](#features)

## Introduction

Real time application where you can communicate directly with other browser in the same path.
In this project `Socket.io` is used for creating a chat application. 

## Socket.io

The important thing that is new with this package is knowing when and what to serve via `Server` and in the `Client`.

__C o n t r o l__

Be in control of the application. Serve as much as possible in the server instead of the client. 

__First init__

After installing socket.io and requiring it in your server:

``` terminal
$ npm instal socket.io
```
```js
const io = require('socket.io')
```

The package has to have a connection with the server which will open up a door to connect with others. In this case, other browsers using the same host.

```js
io.on('connection', socket => {

 //everything related to the chat goes here

})
```

Like mentioned, if your code is about the chat, it has to be inside the connection.

__General usage__

Server
```js
//inside the connection

socket.on('events', function(){
} )
```
Here the event is later used in the client-side which listens to the server.

* `socket.emit()`

With socket emit you send a message to everybody.

* `socket.broadcast.emit()`

Broadcast send it to everybody except yourself. This way you won't get dubbel messages.

### Events


Client
```

```