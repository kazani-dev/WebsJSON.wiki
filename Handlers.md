### You can make a handler for a type of "type" with
```py
@WSHandlerInstance.handle("type")
async def typeHandler(ctx, **kwargs):
```

### Or you can make a default handler that will be run when there are no handlers for that type with:
```py
@WSHandlerInstance.handle()
async def defaultHandler(ctx, **kwargs):
```