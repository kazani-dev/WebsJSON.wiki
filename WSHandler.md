### You define a WSHandler instance like
```py
WSHandlerInstance = WebsJSON.WSHandler("ws://ip:port")
```
Any arguments given to WSHandler are passed to websockets.connect, except onConnect and printJSONDecodeError

To create a onConnect function:
```py
async def onConnect(websocket):
    # do something here, like maybe sending a Auth request to the server
    # example auth request with format {"type":"auth", "token":"abcd1234"}
    websocket.send('{"type":"auth", "token":"abcd1234"}')

WSHandlerInstance = WebsJSON.WSHandler("ws://ip:port", onConnect = onConnect)
```
Now when you run 
```py
WSHandlerInstance.connect()
```
That function will be run after connecting.