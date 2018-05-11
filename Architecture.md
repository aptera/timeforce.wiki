```           
                        +------+
                        | User |
                        +---+--+
                            |
                            |
                     +------+----+
                     |   Slack   |
                     +------+----+
                            |
                            |
                            |Real+Time Messaging API
                            |Web Sockets
                            |OAuth2
                            |
                            |
                            |
                            |           Internet
+------------------------------------------------+
                            |           Azure
                            |
                            |
                            |
                    +-------+-------+
                    |  TimeForce    |
                    |  App Service  |
                    +-------+-------+
                            |
                            |
                        XXXX+XXXX
                       XX       XX   +------------+
                       X XXXXXXX X+--+UXXXXXX.json|
                       X         X   +------------+
                       X   1GB   X   +------------+
                       X         X+--+.env        |
                         XXXXXXX     +------------+

                       App Ser^ice
                       Persistent
                       Storage
```

http://asciiflow.com/