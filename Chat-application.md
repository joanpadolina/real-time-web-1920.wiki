# Real-time-web Socket.io Chat

![Imgur](https://imgur.com/fm0CUbZ.png)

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

### General usage

Server
```js
//inside the connection

socket.on('event', function(){
} )
```
Here the event is later used in the client-side which listens to the server.

* `socket.emit()`

With socket emit you send a message to everybody.

* `socket.broadcast.emit()`

Broadcast send it to everybody except yourself. This way you won't get dubbel messages.

### Events list

* `'server message'` // on connect this message shows up
* `'new-user'` // if input has been filled for the username, this wil show up after
* `'user-connected'` // the message that get broadcasted at first login
* `'send-chat-message'` 
* `'chat-message'`
* `'message-command'` // some triggers for the api fetch
* `'command-message'` // the message that triggers the result from fetch
* `'disconnect'` // bye bye user

## Features

### No no words

This chat has a blacklist for curse words because this chat is PG13. Curse word are now rejected with the use of a Regex.

```js
noNoWords.forEach(word => {
        data.message = data.message.replace(new RegExp(word, 'g'), '****')
    })
```


### Giphies

There is now a trigger when you want to use a random gif from [Giphy](www.giphy.com).
Magic word is: `/g` and you can place whatever you want!

