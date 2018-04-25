# Overview

```txt
client.js <--+--> gopheron.go <-+-> gopheron_view.js <==> main.js
             |                  |                           ^
gopheronrc <-+                  +---------------------------+

<-> : socket.io
<=> : ipc
```

# External Commands

## gopher send

show messages.

## gopher stop

stop moving.

## gopher front

bring to front.

# Internal Commands

## news

show messages.

## stop

stop moving.

## front

bring to front.

```txt
                                         
       +-----------+    +------------+  
       | client 1  |    | client 2   |  
       |           |    |            |  
       +-----+-----+    +-----+------+
             |                  |
             +----------+-------+
                        |
                        v
             +--------------------+
             |  gopheron.go       |
             |                    |
             +----------+---------+
                        ^
                        |
          +-------------+-------+
          |                     |
          v                     v
     +---------+      +------------------+
     | main.js |      | gopheron_view.js | 
     |         |      |                  |
     +---------+      +------------------+
```