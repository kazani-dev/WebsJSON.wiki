# Defining a WSHandler instance
You define a WSHandler instance like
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

# Using WSS
To use WSS instead of WS, you need to add
```py
import pathlib
import ssl

ssl_context = ssl.SSLContext(ssl.PROTOCOL_TLS_CLIENT)
localhost_pem = pathlib.Path(__file__).with_name("localhost.pem")
ssl_context.load_verify_locations(localhost_pem)
```
You also need to add the keyword argument to WSHandler like:
```py
WSHandlerInstance = WebsJSON.WSHandler("ws://ip:port", ssl=ssl_context) 
# You can use onConnect with this, I just removed it for this example
```