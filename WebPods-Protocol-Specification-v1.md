## Abstract

The following describes the protocol used by WebPods to publish data gathered by diirt (pvmanager).

## Status
Final. A few things were added to the protocol, but they are not included in the implementation. These are marked as Not Yet Implemented (NYI), and will be added in a future versions.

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
maxRate    | ms between events | 1000 ms | Default max rate to send updates to the client for each pv. Must be >= 20 ms.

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

If the server receives a malformed message (i.e. unsupported message name, missing mandatory parameters, ...), it will reply with an "error" event message. If the id is missing, or if the whole message is not parseable, '-1' will be used as an id.

### Client to server messages

#### Subscribe

A client can subscribe to a channel by sending the server a subscribe message formatted as follows:

    {
        “message” : “subscribe”,
        “id” : <unique-id-integer>,
        “channel” : <channel-name>,
        (optional, NYI) “type” :<expected-value-type-string>,
        (optional) “maxRate” : <max-rate-ms-integer>
        (optional) “readOnly” : <boolean>
    }

After receipt of this message, the server will start sending a stream of "event" messages, with connection/value/error notifications with the same id. The client-side generated id is used to guarantee correct matching between the subscription request and the events that follow it. While the id must be unique, it need not be sequential (the intent is to simplify the client in multi-threaded application, not to encourage non sequential id creation). If the request uses the same id for a current subscription, an error message will be sent on the same id and the subscribe will have no effect (i.e. the previous channel is the one open). If the request uses the same id for a terminated subscription (i.e. unsubscribe was successfully called), no error is given and the channel is open normally (the intent is to avoid wasting server resources in id tracking, not to encourage the use of old ids).

Type, maxRate and readOnly are optional. readOnly is true by default. type is “anything”, as given by the channel. Default maxRate is the one specified at connection. maxRate must be >= 20 ms.

Multiple subscriptions to the same channel are allowed and they result in multiple independent streams.

(NOTE: we still need to settle on how the all values between notifications are sent. The preference would be to use a function, instead of an optional parameter. This, though, may mean extra configuration steps)

#### Unsubscribe

A client can, at any moment, unsubscribe from a channel by sending the server an unsubscribe message formatted as follows:

    {
        “message” : “unsubscribe”,
        “id” : <unique-id-integer>,
    } 

The id must match the one used during subscription. If the channel was already unsubscribed, or it was never subscribed in the first place, an error event is sent.

#### Write

Write is a WS text message sent by the client to modify a value of a pv.

    {
        “message” : “write”,
        “id” : <unique-id-integer>,
        “value” : <json-value>
    }

#### Pause

Write is a WS text message sent by the client to stop notification for a pv.

    {
        “message” : “pause”,
        “id” : <unique-id-integer>,
    }

#### Resume

Write is a WS text message sent by the client to resume notification for a pv.

    {
        “message” : “resume”,
        “id” : <unique-id-integer>,
    }

### Server to client messages

#### Event

Events are sent from the server to inform the client of channel updates. The form of the message is one of the following:

    {
        “message” : “event”,
        “id” : <unique-id-integer>,
        “type” : “connection”,
        “connected” : <boolean>,
        “writeConnected” :<boolean>
    }



    {
        “message” : “event”,
        “id” : <unique-id-integer>,
        “type” : ”value”,
        “value” : <json-value>
    }

The payload of the value will typically be a serialized VType. See [[JSON vType serialization|JSON-serialization-for-vTypes-v1]].

    {
        “message” : “event”,
        “id” : <unique-id-integer>,
        “type” : ”error”,
        “error” : <message-string>
    }

The 'error' field contains a human readable string describing the error. For those errors that are not relatable to any channel, the 'id' will be set '-1'.

    {
        “message” : “event”,
        “id” : <unique-id-integer>,
        “type” : ”writeCompleted”,
        “successful” : <boolean>,
        “error” : <message-string>
    }

The 'error' field contains a human readable string describing the error, and will only be present if the operation was not successful.

