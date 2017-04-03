# External Commands

## gopher send

show messages.

## gopher stop

stop moving.

# Internal Commands

## news

show messages.

## stop

stop moving.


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