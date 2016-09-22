# DummyApi docs

## API URI: http://dummyapi.kodalagom.se/api

### Posts
Get: /posts<br>
Get: /posts/:id<br>
Post: /posts<br>
Delete: /posts/:id<br>
<br>
#### Post model
id: number (integer)<br>
title: string<br>
author: string<br>
postDate: date<br>
body: string<br>
<br>
### Messages
Get: /messages<br>
Get: /messages/:id<br>
Post: /messages<br>
Delete: /messages/:id<br>
<br>
#### Message model:
id: number (integer)<br>
author: string<br>
timeSent: date<br>
body: string<br>
channelId: number (integer)<br>
channel: object<br>
<br>
### Channels<br>
Get: /channels<br>
Get: /channels/:id<br>
Post: /channels<br>
Delete: /channels/:id<br>
#### Channel model:
id: number (integer)<br>
name: string<br>
messages: array