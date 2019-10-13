# API
Library provides three useful hooks to improve work with socket.io client in React app.
## useSocket
Get socket.io instance wherever you want.

```
const socket = useSocket();
```

Returns `socket.io` client instance. [Docs](https://socket.io/docs/client-api/#io-url-options)

## useEmit
Get `socket.io` client emit method wherever you need it.
```
const emit = useEmit();

emit(eventName, eventData); // emits event to the socket server
```

Returns socket.io emit method. [Docs](https://socket.io/docs/client-api/#socket-emit-eventName-%E2%80%A6args-ack)

## useListener
Wrapper for `socket.io` client `on` method. [Docs](https://socket.io/docs/client-api/#socket-on-eventName-callback)
```
useListener(eventName, callback); // wraps socket.on method

const [subscribeEvent, unsubscribeEvent] = useListener(eventName, callback); 
```

Returns array with two functions:
1. subscribe to the event
2. unsubscribe from the event