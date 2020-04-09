# Real-time-web Socket.io Chat

![Imgur](https://imgur.com/fm0CUbZ.png)

## Table of Contents
1. [Introduction](#introduction)
1. [Socket.io](#socket.io)
1. [Api](#api)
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

## Api

This project uses the api from GIPHY where you can search up giphies. The limit has been set to 1 gif per search. So this is what gets rendered in the client.

Json Data

```
{
  frames: '52',
  hash: 'dea757acbccd153e3a43a0c943211e5b',
  height: '200',
  mp4: 'https://media1.giphy.com/media/xT9IgG50Fb7Mi0prBC/giphy.mp4?cid=9f4111ca4a3687ac83c34b6cba6f26a740763194d0785dc3&rid=giphy.mp4',
  mp4_size: '188667',
  size: '1532237',
  url: 'https://media1.giphy.com/media/xT9IgG50Fb7Mi0prBC/giphy.gif?cid=9f4111ca4a3687ac83c34b6cba6f26a740763194d0785dc3&rid=giphy.gif',
  webp: 'https://media1.giphy.com/media/xT9IgG50Fb7Mi0prBC/giphy.webp?cid=9f4111ca4a3687ac83c34b6cba6f26a740763194d0785dc3&rid=giphy.webp',
  webp_size: '653964',
  width: '400'
}

```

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

