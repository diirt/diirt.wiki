WARNING: this is still a draft. The specification is not yet considered finished. It will be complete only when a fully tested end-to-end system has proved to work with reasonable performance. NYI stands for Not Yet Implemented.

## Introduction

The Web PODS (Protocol Oriented Distribution Service) protocol is based on WebSockets, and aims to provide  real-time publish/subscribe communication.

A client connects to the server by creating a Web Socket **session**, and within that session can subscribe to as many **channels** as it wants. Each channel represents a self-consistent piece of information (i.e. current readout, voltage setpoint, a historical time series, ...) identified by a **unique channel name**. The server configuration allows to map channel names to different protocols (ca, pva, file, ...) or to formulas.

All messages and payloads are serialized through JSON for increased compatibility. The protocol allows the possibility that, in the future, some form of binary serialization will also be supported. This can be achieved by a future option at session creation.

### Related documents

Related specifications we reviewed before compiling this specification:
* [WebSockect specification] (https://tools.ietf.org/html/rfc6455)
* [Proposed extensions to WebSockets](http://tools.ietf.org/html/draft-tamplin-hybi-google-mux-03)
* [WebPDA specification](http://webpda.org/documentation/Specification.html)
* [STOMP specification](http://stomp.github.io/stomp-specification-1.1.html)

## Session

The duration of a session coincides with the duration of a WebSocket session, therefore the creation/destruction coincide with the connection/disconnection.

### Connect

A session is started by connecting to the URL of the format:

    ws://[server]/web-pods/socket?[connPar1]=[value1]&...

The actual location of the socket will depend on the deployment: here it is assumed to be deployed under the "web-pods" server directory.

Parameters to the connection are encoded in http request parameters, and they provide a mechanism of future expansion of the protocol. Valid connection parameters:

Name       | Value        | Default | Description
---------- | ------------ | ------- | ---------------
updateRate (NYI) | number in ms | 1000 ms | Max rate to send updates to the client for each pv

### Disconnect

On WS disconnection, the session is closed and all open channels are automatically closed.

### Security (AuthZ/AuthN)

Secure communication is provided by the use of wss://, which also includes authentication. (NOTE: From preliminary tests, we have seen that browsers provide little support for authentication for web sockets. When connecting to a secured socket that requires BASIC authentication, the common behavior seems to not be to prompt the user for credentials, but to simply fail.)

(NYI) For authorization, a configuration file will allow to specify which channels are authorized based on:
* Channel name
* Client IP address
* Username (as defined by wss authentication)
* Role (as defined by web container)
* Group (as defined by PAM in case of UNIX authentication)

### Keep alive and reconnects

(NYI) We current plan to use the standard ping/pong mechanism of WebSockets to implement keep alive messages. (NOTE: while researching, we discovered that the ping/pong mechanism has some limitation. The browser implementations of WebSocket clients do not seem to implement the "send ping". No client implementation allows the notification for received pong, which means that the client will have to implement it's own mechanism as well.)

## Messages

Once a session is established, the client and the server can start exchanging messages. All messages are JSON objects, passed as WebSocket text messages. This means that, in general, messages are verbose, but all major languages provide parsers out of the box. The tradeoff is therefore to increased compatibility than performance.

All message include a "message" field with the name of the message. In the future, the protocol can be extended by adding new messages. Since the communication is not symmetric, we distinguish between messages that the client can send to the server, and messages that the server can send to the client.

(NYI) If the server receives a malformed message (i.e. unsupported message name, missing mandatory parameters, ...), it will reply with an "error" message.

### Client to server messages

#### Subscribe

Client to server message. A client can subscribe to a channel by sending the server a subscribe message formatted as follows:

    {
        “message” : “subscribe”,
        “id” : [unique-id-integer],
        “channel” : [channel-name],
        (optional, NYI) “type” : [expected-value-type-string],
        (optional) “maxRate” : [max-rate-ms-integer]
        (optional) “readOnly” : [boolean]
    }

The id must be unique, and will be used in responses to identify the subscription. If the same id is reused, an error message will be sent to the same id. Type, maxRate and readOnly are optional. readOnly is true by default. default type is “anything”, whatever the pv is. Default maxRate is the one specified at connection.

All values (instead of latest value only) is tentatively a formula function (need to double check how to do it).

### Unsubscribe

Unsubcribe is a WS text message sent by the client to close a pv.

    {
        “message” : “unsubscribe”,
        “id” : [unique-id-integer],
    } 

### Event

Event is a WS text message sent by the server to notify of a pv change.

    {
        “message” : “event”,
        “id” : [unique-id-integer],
        “type” : “connection”,
        “connected” : true,
        “writeConnected” : false
    }
    {
        “message” : “event”,
        “id” : [unique-id-integer],
        “type” : ”value”,
        “value” : [json-value]
    }
    {
        “message” : “event”,
        “id” : [unique-id-integer],
        “type” : ”error”,
        “error” : [message-string]
    }
    {
        “message” : “event”,
        “id” : [unique-id-integer],
        “type” : ”writeCompleted”,
        “successful” : [boolean],
        “error” : [possible-error-string]
    }

Future: combine the events into one message?

### Write

Write is a WS text message sent by the client to modify a value of a pv.

    {
        “message” : “write”,
        “id” : [unique-id-integer],
        “value” : [json-value]
    }

### Pause

Write is a WS text message sent by the client to stop notification for a pv.

    {
        “message” : “pause”,
        “id” : [unique-id-integer],
    }

### Resume

Write is a WS text message sent by the client to resume notification for a pv.

    {
        “message” : “resume”,
        “id” : [unique-id-integer],
    }


