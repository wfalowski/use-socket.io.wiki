Library provides three useful hooks to improve work with socket.io client in React app.

## Provider
Setup use-socket.io library provider

```
<Provider url={HOST_URL} options={SOCKET_OPTIONS} namespaces={NAMESPACES}>
    <App />
</Provider>
```
| Field | Type | Required | Description |
|---|---|---|---|
| url | string | yes | Socket server connection url |
| options | string | no | Socket.io connection options |
| namespaces | Array(string) | no | Provide namespaces which you would like to be connected to |

Provide socket.io client in application context.

## useSocket
Get socket.io instance wherever you want.

```
const socket = useSocket(namespace);
```
| Field | Type | Required | Description |
|---|---|---|---|
| namespace | string | no | Use namespace connection |

Returns `socket.io` client instance. [Docs](https://socket.io/docs/client-api/#io-url-options)

## useEmit
Get `socket.io` client emit method wherever you need it.
```
const emit = useEmit(options);

emit(eventName, eventData); // emits event to the socket server
```

| Field | Type | Required | Description |
|---|---|---|---|
| options | object | no | useEmit hook options |
| options.namespace | string | no | Use namespace connection |
| options.compress | boolean | no | Should emit data be compressed |

Returns socket.io emit method. [Docs](https://socket.io/docs/client-api/#socket-emit-eventName-%E2%80%A6args-ack)

## useListener
Wrapper for `socket.io` client `on` method. [Docs](https://socket.io/docs/client-api/#socket-on-eventName-callback)
```
useListener(eventName, callback, options); // wraps socket.on method

const [subscribeEvent, unsubscribeEvent] = useListener(eventName, callback, options); 
```

| Field | Type | Required | Description |
|---|---|---|---|
| eventName | string | yes | Name of event which should be handled |
| callback | function | yes | Socket.on callback function |
| options | object | no | Additional configuration options |
| options.autoSubscribe | boolean | no | If set to false hook doesn't automatically subscribe for the event |
| options.namespace | string | no | Use namespace connection |

Returns array with two functions:
1. subscribe to the event
2. unsubscribe from the event

## EVENTS
Socket.io built-in events
```
import { EVENTS } from '@scripters/use-socket.io'

emit(EVENTS.PING);
```

Returns all built-in socket.io client events.