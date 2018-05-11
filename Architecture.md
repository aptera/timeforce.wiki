```
              Unsaved               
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
                            |Real-Time Messaging API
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
                       X   1GB   X
                       X         X
                       X         X
                         XXXXXXX

                       App Service
                       Persistent
                       Storage
```