
DWN Transport Protocol
==================

**Specification Status:** Draft

**Latest Draft:**
  https://dwn-transport-spec.pages.dev
<!-- -->

**Editors:**
~ [Liran Cohen](https://www.linkedin.com/in/itsliran/) (Enbox)

**Participate:**
~ [GitHub repo](https://github.com/enboxorg/dwn-transport-spec)
~ [File a bug](https://github.com/enboxorg/dwn-transport-spec/issues)
~ [Commit history](https://github.com/enboxorg/dwn-transport-spec/commits/main)

------------------------------------

## Abstract

The [Decentralized Web Node (DWN) specification](https://dwn-spec.pages.dev)
defines what a node does with a message. It does not say how a message reaches
a node. This specification does: it defines how a client finds the servers
that host a DID's node, and how it exchanges messages with them over HTTP and
WebSocket.

It covers:

- finding a DID's servers from its DID document;
- the JSON-RPC messages that carry DWN messages and replies;
- the HTTP binding, for requests and for record data of any size;
- the WebSocket binding, for subscriptions;
- a small read-only REST interface for public data;
- how a server describes itself, and how a tenant registers with one; and
- the *Local Node Profile*, for a server that runs on the user's own device.

## Status of This Document

DWN Transport Protocol is a _DRAFT_ specification under development by
[Enbox](https://enbox.org). It is a companion to the
[DWN specification](https://dwn-spec.pages.dev), and describes the
transport as implemented by the reference implementation,
[enboxorg/enbox](https://github.com/enboxorg/enbox).

The specification will be updated to incorporate feedback. We encourage
reviewers to submit
[GitHub Issues](https://github.com/enboxorg/dwn-transport-spec/issues) as the
means by which to communicate feedback and contributions.

The key words "****MUST****", "****MUST NOT****", "****REQUIRED****",
"****SHALL****", "****SHALL NOT****", "****SHOULD****", "****SHOULD NOT****",
"****RECOMMENDED****", "****MAY****", and "****OPTIONAL****" in this document
are to be interpreted as described in [[spec:RFC2119]].

Where this document gives a number as what "the reference server" or "the
reference client" does, the number is a default of the reference
implementation and not a requirement.

## Terminology

[[def:Decentralized Web Node, Decentralized Web Nodes, DWN, Node, Nodes]]
~ A personal data store and message relay, as defined in the
[DWN specification](https://dwn-spec.pages.dev).

[[def:Tenant, Tenants]]
~ The DID whose data a [[ref:Node]] holds. Every request names the tenant it is
addressed to.

[[def:DWN Server, DWN Servers, Server]]
~ A service that hosts the [[ref:Nodes]] of one or more [[ref:Tenants]] and
exposes them over the transports defined here.

[[def:DWN Client, DWN Clients, Client]]
~ Any software that sends requests to a [[ref:DWN Server]]: an application, a
wallet, a command-line tool, a sync client, or another server.

[[def:Service Endpoint, Service Endpoints]]
~ A URL, published in a DID document, at which a [[ref:DWN Server]] hosts the
[[ref:Node]] of that DID.

[[def:Subscription, Subscriptions]]
~ A stream of messages that a [[ref:Server]] pushes to a [[ref:Client]] over a
WebSocket connection, in answer to a `RecordsSubscribe` or `MessagesSubscribe`
message.

[[def:Progress Token]]
~ A position in a tenant's message feed, `{ streamId, epoch, position, messageCid? }`,
as defined in the DWN specification. A client ****MUST NOT**** synthesize or
modify its fields, and compares `position` as an arbitrary-precision integer
(not lexicographically) only within the same `(streamId, epoch)` domain.

[[def:Local Node]]
~ A [[ref:DWN Server]] that runs on the user's own device and accepts
connections only from that device. See
[Local Node Profile](#local-node-profile).

[[def:Discovery File]]
~ The file `~/.enbox/dwn.json`, in which a [[ref:Local Node]] tells other
programs on the device where it is listening.

## Overview

| A client wants to | It uses |
|---|---|
| Find a DID's servers | The DID document's `DecentralizedWebNode` service ([Service Endpoint Discovery](#service-endpoint-discovery)) |
| Send a DWN message and get the reply | `dwn.processMessage` over HTTP, or over WebSocket for non-`RecordsWrite` messages without streamed data (including inline `RecordsRead`) |
| Write or read record data of any size | `dwn.processMessage` over HTTP; the data travels in the body |
| Deliver a message during synchronization | `dwn.applyReplicatedMessage` |
| Follow changes as they happen | `rpc.subscribe.dwn.processMessage` over WebSocket |
| Read public data with a plain `GET` | The [REST Convenience API](#rest-convenience-api) |
| Learn a server's limits and requirements | `GET /info` |

A server does not authenticate callers at the transport layer, except under
the [Local Node Profile](#local-node-profile). Authority comes from the
signatures on the DWN messages themselves, which the node verifies.

## Service Endpoint Discovery

### DID Document Service Entry

A DID names its servers in its DID document, in a service entry:

- `id` ****MUST**** be `<did>#dwn`.
- `type` ****MUST**** be `DecentralizedWebNode`.
- `serviceEndpoint` ****MUST**** be a URL string, or a non-empty array of URL
  strings. Several URLs name several servers that hold the same data.

::: example DID Document with a DWN Service Entry
```json
{
  "id": "did:example:alice",
  "service": [{
    "id": "did:example:alice#dwn",
    "type": "DecentralizedWebNode",
    "serviceEndpoint": [
      "https://dwn.example.com",
      "https://dwn-backup.example.com"
    ]
  }]
}
```
:::

A client finds the entry by its `id`, also accepting the relative forms `#dwn`
and `dwn`. Resolving a DID for its endpoints has one of four outcomes:

| Outcome | Meaning |
|---|---|
| `ready` | The entry is present and well formed. The result is its endpoint URLs, normalized |
| `service-missing` | The DID document has no such entry. This is not an error for a DID that needs no node, such as a delegate |
| `service-malformed` | The entry has the wrong `type`, or a `serviceEndpoint` that is not a URL string or a non-empty array of valid URL strings |
| `resolution-failed` | The DID itself could not be resolved |

### Endpoint URLs

- An endpoint URL ****MUST**** use `https:` or `http:`. A server reachable over a
  network ****SHOULD**** use `https:`.
- An endpoint URL ****MUST NOT**** have a query or a fragment.
- A client normalizes endpoint URLs by removing trailing `/` characters, and
  drops duplicates.
- Every path in this specification is relative to the normalized endpoint URL.
  The reference server serves from the root path only, so a deployment that
  publishes an endpoint with a path prefix has to strip the prefix before
  requests reach the server.

### Several Endpoints

When a DID lists several endpoints, each is a server holding the same DID's
data.

- A client ****SHOULD**** try another endpoint when a transport or RPC request
  to one fails; when a `RecordsRead` answers that the server does not hold a
  record's data (DWN status `410`, returning `entry.recordsWrite`), a caller
  that needs the data ****SHOULD**** retry the read against another endpoint.
- A sync client keeps each endpoint in agreement with its own node separately,
  as the [DWN Sync Protocol](https://dwn-sync-spec.pages.dev) defines.

### Server-Side Forwarding and Record Delivery

A server ****MAY**** pass on messages it has just accepted so that other
servers learn of them sooner than synchronization alone would deliver them.
Both mechanisms below are optional and best-effort; neither replaces the
[DWN Sync Protocol](https://dwn-sync-spec.pages.dev), which is what guarantees
agreement.

1. **Forwarding to the tenant's other endpoints.** After accepting a
   `RecordsWrite` or `RecordsDelete` for a tenant, the server resolves the
   tenant's DID and sends the message, unmodified and with its data, to each
   of the tenant's other endpoints.
2. **Delivery to participants.** After accepting a `RecordsWrite` at a module
   path whose rule set has `$delivery: "direct"`, the server determines the
   participants for the record — its `recipient`, the holders of the roles its
   rules name, and the authors or recipients of the ancestors its rules name —
   and sends the message and its data to each participant's endpoints.
   `$delivery: "subscribe"` is accepted in module definitions and has no
   server push behavior.

Both send the original signed message with `dwn.processMessage`, so the
receiving node validates it exactly as it would from any other sender. The
sending server inspects the response:

- **Accepted:** HTTP `409`, or HTTP `200` carrying DWN reply status `200`,
  `202`, `204`, or `409`.
- **Do not retry:** permanent HTTP `4xx`, permanent DWN rejections inside HTTP
  `200` (such as DWN `401`), or permanent JSON-RPC errors ****SHOULD NOT****
  be retried; a permanent JSON-RPC error takes precedence over general HTTP
  `500` retry guidance.
- **Retryable:** `408`, `429`, `5xx`, network errors, or malformed JSON-RPC
  responses ****MAY**** be retried.

A server ****SHOULD**** suppress duplicate forwarding or delivery loops for
recently dispatched messages.

When resolving endpoints for these two features, a server considers every
service of type `DecentralizedWebNode` regardless of `id`, accepts both bare
URL strings (treated as `full`) and `{ "url": "<endpoint URL>", "dataRetention": "full" | "cache" }`
objects, and ****SHOULD**** try `full` endpoints ahead of `cache` endpoints.

A server does not fetch record data it lacks from other endpoints on a
reader's behalf. A read of a record whose data it does not hold answers `410`.

## JSON-RPC Messages

Every exchange between a [[ref:Client]] and a [[ref:Server]] is a
[JSON-RPC 2.0](https://www.jsonrpc.org/specification) request and response.
Batches are not supported.

### Requests

```json
{
  "jsonrpc": "2.0",
  "id": "b5e5c5a0-3e2a-4c1d-8f7e-1a2b3c4d5e6f",
  "method": "dwn.processMessage",
  "params": {
    "target": "did:example:alice",
    "message": {
      "descriptor": {
        "interface": "Records",
        "method": "Query",
        "messageTimestamp": "2026-06-01T00:00:00.000000Z",
        "filter": {
          "module": "https://social.example/modules/feed",
          "modulePath": "post"
        }
      }
    }
  }
}
```

A request ****MUST**** be a JSON object. A server ****MUST**** reject a
non-object JSON payload (such as an array, string, number, boolean, or `null`)
with `-50400` (`BadRequest`, HTTP `400`).

- `jsonrpc` — ****MUST**** be `"2.0"`.
- `id` — ****OPTIONAL****. When present, ****MUST**** be a string or a finite
  IEEE 754 binary64 number (see [[spec:RFC8259]] §6). A client ****SHOULD****
  use a string (such as a fresh UUID) for exact correlation. A server
  ****MUST**** reject `id: null`, a number outside the finite IEEE 754
  binary64 range, or any other type with `-32600` (`InvalidRequest`, response
  `id: null`, HTTP `400`). When `id` is omitted, the server generates a
  response `id`.
- `method` — ****MUST**** be a string naming one of the [methods](#methods)
  below. A non-string `method` is rejected with `-32600` (HTTP `400`); an
  unknown method name is rejected with `-32601` (HTTP `400`).
- `params` — the method's parameters. For `dwn.processMessage` and
  `dwn.applyReplicatedMessage`, `params` ****MUST**** be a JSON object with a
  string `target` and a JSON object `message` containing a JSON object
  `descriptor`; otherwise the server ****MUST**** reject the request with
  `-32602` (`InvalidParams`, HTTP `400`).
- `subscription` — `{ "id": "<subscription ID>" }`. Present on the three
  subscription methods only. The ID is chosen by the client and names the
  subscription on its connection.

### Responses

A response carries the `id` of its request (including on error responses such
as quota rejections), and either `result` or `error`. When a request had an
invalid or `null` `id`, the error response carries `id: null`; when no request
could be parsed, the server chooses an `id`.

```json
{
  "jsonrpc": "2.0",
  "id": "b5e5c5a0-3e2a-4c1d-8f7e-1a2b3c4d5e6f",
  "result": {
    "reply": { "status": { "code": 200, "detail": "OK" }, "entries": [] }
  }
}
```

```json
{
  "jsonrpc": "2.0",
  "id": "b5e5c5a0-3e2a-4c1d-8f7e-1a2b3c4d5e6f",
  "error": {
    "code": -50429,
    "message": "RateLimitExceeded: tenant rate limit exceeded, retry after 5s",
    "data": { "retryAfterSec": 5 }
  }
}
```

The two layers of outcome are separate. A JSON-RPC `error` means the server
did not hand the message to the node, or could not. Once the node has
processed the message, the response is a JSON-RPC success, and the node's own
verdict is the `status` inside `result.reply`. A reply with status `401`,
`409`, or `410` is therefore still a JSON-RPC success.

### Error Codes

| Code | Name | Sent when |
|---|---|---|
| `-32600` | `InvalidRequest` | Invalid `id` or non-string `method`; `rpc.subscribe.*` or `rpc.ack` over HTTP; missing `subscription` on `rpc.subscribe.*` (or a `Subscribe` message); tenant quota exceeded; or non-retryable write-policy rejection |
| `-32601` | `MethodNotFound` | The method is unknown |
| `-32602` | `InvalidParams` | Missing or invalid `params` (see [Requests](#requests) and [Methods](#methods)), missing `subscription` or invalid `cursor` on `rpc.ack`, an ID already in use when opening a subscription, an unknown ID when closing one, a method disallowed on this transport, or inbound `descriptor.dataSize` exceeding `maxFileSize` |
| `-32603` | `InternalError` | The server failed unexpectedly, or a server write policy rejects a mutating message as retryable |
| `-50400` | `BadRequest` | The HTTP framing is malformed, the JSON-RPC envelope is not a JSON object, or a WebSocket frame is empty or not valid JSON |
| `-50401` | `Unauthorized` | A server write policy denies authorization for a mutating message (distinct from a node-level `401` inside `result.reply`) |
| `-50403` | `Forbidden` | The caller may not use an option reserved for local callers |
| `-50429` | `TooManyRequests` | The tenant's rate limit (or a write-policy rate limit) is exceeded. `data.retryAfterSec` (when present) says when to retry |
| `-32700`, `-50409` | `ParseError`, `Conflict` | Reserved |
| `-32300` | `TransportError` | Never sent. A client reports it locally when a connection is lost with requests outstanding |

**Quota.** A server that limits how many messages or bytes a tenant may store
refuses a write over the limit with `-32600`, echoing the request's `id`, with
`data.code` set to `TenantMessageQuotaExceeded` or
`TenantStorageQuotaExceeded`. The same code appears at the start of `message`.

**Write policy.** A server ****MAY**** enforce admission or write policies on
mutating messages (`RecordsWrite`, `RecordsDelete`, `ModulesConfigure`) before
reading record data streams or passing the message to the node. A rejection
echoes the request's `id`, carries a machine-readable `data.code`, and maps to
a JSON-RPC error code and HTTP status: `401` with `-50401`, `429` with
`-50429`, `5xx` (or a retryable policy denial) with `-32603`, or another
non-retryable `4xx` (such as `403`) with `-32600`.

**Retrying.** A client treats `-32600`, `-32602`, `-50400`, `-50401`,
`-50403`, and `-50409` as final: repeating the request will not help. A quota
error is the exception, since it may clear later; a sync client retries it on
a schedule (see the [DWN Sync Protocol](https://dwn-sync-spec.pages.dev)).

### Methods

| Method | HTTP | WebSocket | Purpose |
|---|---|---|---|
| `dwn.processMessage` | Yes | In part | Process a DWN message |
| `dwn.applyReplicatedMessage` | Yes | In part | Admit a message during synchronization |
| `rpc.subscribe.dwn.processMessage` | No | Yes | Open a subscription |
| `rpc.subscribe.close` | No | Yes | Close a subscription |
| `rpc.ack` | No | Yes | Acknowledge subscription messages |
| `rpc.ping` | Yes | Yes | Check that a connection is alive |

A server ****MUST**** answer a subscription method (`rpc.subscribe.*`) or
`rpc.ack` sent over HTTP with `-32600` (HTTP `400`).

#### `dwn.processMessage`

Processes one DWN message at the tenant's node.

- **Parameters:** `target`, the tenant's DID; and `message`, the DWN message.
- **Result:** `{ "reply": <the node's reply> }`.

Record data handling depends on the method and transport:

- **`RecordsWrite`:** Record bytes travel in the HTTP request body (see
  [Request Framing](#request-framing)). A server ****MUST**** reject every
  `RecordsWrite` sent with `dwn.processMessage` over WebSocket with `-32602`.
- **`RecordsRead`:** For an authorized live record, a server ****MUST****
  return the first matching reply shape below (codes are DWN statuses; the
  inline threshold is defined in the
  [DWN specification](https://dwn-spec.pages.dev)):

  | Request | Observable reply |
  |---|---|
  | `includeReplicationSupport: true` (HTTP or WebSocket) | JSON reply with `entry` metadata and `support`, omitting `entry.encodedData` and `entry.data` (see the [DWN Sync Protocol](https://dwn-sync-spec.pages.dev)) |
  | HTTP | `200` with record bytes in the HTTP response body (see [HTTP Responses](#http-responses)), or `410` if the server does not hold the bytes |
  | WebSocket (inline bytes available) | `200` JSON reply with `entry.recordsWrite` (no nested `encodedData`), `entry.initialWrite` if updated, and unpadded base64url `entry.encodedData` (no `entry.data`) |
  | WebSocket (no inline bytes) | `200` JSON reply with `entry.recordsWrite` (`entry.initialWrite` if updated), omitting `entry.encodedData` and `entry.data` (not `410`) |

  If an ordinary WebSocket read (without `includeReplicationSupport: true`)
  returns DWN `200` with a live record and no `entry.encodedData`, a client
  needing the bytes ****SHOULD**** retry over HTTP (an empty string `""` is a
  complete zero-byte payload). To obtain record bytes after a
  replication-support request, issue a separate ordinary read.
- **`MessagesRead`:** Over HTTP, record bytes (when present) travel in the HTTP
  response body. Over WebSocket, `MessagesRead` replies omit record bytes, so a
  client that needs them ****SHOULD**** use HTTP.

::: example WebSocket `RecordsRead` Reply with Inline Data
```json
{
  "jsonrpc": "2.0",
  "id": "req-read-1",
  "result": {
    "reply": {
      "status": { "code": 200, "detail": "OK" },
      "entry": {
        "recordsWrite": { "...": "..." },
        "encodedData": "SGVsbG8sIHdvcmxkIQ"
      }
    }
  }
}
```
:::

Inline `encodedData` in query and subscription replies travels inside the JSON
reply itself on both transports.

#### `dwn.applyReplicatedMessage`

Admits one message that a sync client is copying from another node. The node
applies the same rules as for `dwn.processMessage`, but answers with a
structured outcome that tells the client what to do next. The outcomes, and
when a node reports each, are defined by the
[DWN Sync Protocol](https://dwn-sync-spec.pages.dev).

```json
{
  "jsonrpc": "2.0",
  "id": "c6f6d6b1-4f3b-4d2e-9a8f-2b3c4d5e6f70",
  "method": "dwn.applyReplicatedMessage",
  "params": {
    "target": "did:example:alice",
    "message": {
      "recordId": "bafyreia1b2c3d4e5f6g7h8i9j0k1l2m3n4o5p6q7r8s9t0u1v2w3x4y5z6",
      "contextId": "bafyreia1b2c3d4e5f6g7h8i9j0k1l2m3n4o5p6q7r8s9t0u1v2w3x4y5z6",
      "descriptor": {
        "interface": "Records",
        "method": "Write",
        "module": "https://social.example/modules/feed",
        "modulePath": "post",
        "dataCid": "bafkreihdwdcefgh4dqkjv67uzcmw7ojee6xedzdetojuzjevtenxquvyku",
        "dataSize": 13,
        "dataFormat": "text/plain",
        "dateCreated": "2026-06-01T00:00:00.000000Z",
        "messageTimestamp": "2026-06-01T00:00:00.000000Z"
      },
      "authorization": {
        "signature": {
          "payload": "eyJkZXNjcmlwdG9yQ2lkIjoiYmFmeXJlaWExYjJjMyJ9",
          "signatures": [
            {
              "protected": "eyJhbGciOiJFZERTQSIsImtpZCI6ImRpZDpleGFtcGxlOmFsaWNlI2tleS0xIn0",
              "signature": "MEUCIQDf1a2b3c4d5e6f7g8h9i0j1k2l3m4n5o6p7q8r9s0t1u2v3w"
            }
          ]
        }
      }
    },
    "encodedData": "SGVsbG8sIHdvcmxkIQ"
  }
}
```

- `target` — ****REQUIRED****. The tenant's DID.
- `message` — ****REQUIRED****. The DWN message. It ****MUST NOT**** contain `encodedData`.
- `encodedData` — ****OPTIONAL****. The record's data as unpadded base64url (an empty string `""` supplies `0` bytes), for a caller that cannot send a body stream, such as over WebSocket. Its decoded length ****MUST**** equal `descriptor.dataSize` and ****MUST NOT**** exceed the server's `maxFileSize`. Over HTTP the data normally travels in the body stream instead; if a request supplies both, the server uses `encodedData`. Omitting both `encodedData` and a body stream supplies no data.
- `ancestryOnly` — ****OPTIONAL****. If present it ****MUST**** be `true`. It states that the caller is deliberately sending an initial `RecordsWrite` without its data, so that the node can validate the record's descendants. The message ****MUST**** then be an initial `RecordsWrite`, and no data (`encodedData` or HTTP body stream) may accompany it.
- `includeMaterializationConfirmation` — ****OPTIONAL****. `true` asks the node to report whether it holds the record's data. Because the answer reveals what the node stores, a server ****MUST**** accept `true` only over HTTP, and only from a caller authenticated under the [Local Node Profile](#local-node-profile). `false` has no effect.

A request that breaks these parameter rules (including `message.encodedData`,
non-boolean or WebSocket `includeMaterializationConfirmation`, invalid
`ancestryOnly`, or invalid `encodedData`) is answered with `-32602`, except
that `includeMaterializationConfirmation: true` over HTTP from a caller that is
not authenticated as local is answered with `-50403` (checked before
`ancestryOnly` and `encodedData`).

Over WebSocket, a `RecordsWrite` whose `dataSize` is greater than zero is
accepted only with `encodedData` or with `ancestryOnly: true`.

- **Result:** `{ "result": <outcome> }`, where the outcome's `kind` is `Applied`, `Duplicate`, `Superseded`, `Incomplete`, `Deferred`, or `Invalid`. Note the property name: `result.result`, not `result.reply`.

```json
{
  "jsonrpc": "2.0",
  "id": "c6f6d6b1-4f3b-4d2e-9a8f-2b3c4d5e6f70",
  "result": {
    "result": {
      "kind": "Applied",
      "position": {
        "streamId": "8f3a1c2e4b5d6f70",
        "epoch": "6d1e9a8b-7c6d-4e5f-8a9b-0c1d2e3f4a5b",
        "position": "42",
        "messageCid": "bafyreia1b2c3d4e5f6g7h8i9j0k1l2m3n4o5p6q7r8s9t0u1v2w3x4y5z6"
      }
    }
  }
}
```

#### `rpc.subscribe.dwn.processMessage`

Opens a [[ref:Subscription]] on a WebSocket connection. See
[Subscriptions](#carrying-subscriptions).

- **Parameters:** `target`, and `message`, a `RecordsSubscribe` or `MessagesSubscribe` message.
- **`subscription`:** `{ "id": "<ID chosen by the client>" }`. A missing `subscription` is answered with `-32600`, and an ID already in use on the connection with `-32602`.
- **Result:** `{ "reply": <the node's reply> }`.

#### `rpc.subscribe.close`

Closes a subscription.

- **Parameters:** none.
- **`subscription`:** `{ "id": "<subscription ID>" }`. A missing `subscription` is answered with `-32600`, and an unknown ID with `-32602`.
- **Result:** `{ "reply": { "status": 200, "detail": "Accepted" } }` (note that `status` here is the number `200`, not a `{ code, detail }` object).

#### `rpc.ack`

Acknowledges messages received on a subscription. See
[Flow Control](#flow-control).

- **Parameters:** `{ "cursor": <progress token> }`, the `cursor` of the last message being acknowledged.
- **`subscription`:** `{ "id": "<subscription ID>" }`. A missing `subscription` or an invalid `cursor` is answered with `-32602`. If the acknowledgement is otherwise valid but the subscription ID is unknown, the server ignores the acknowledgement and returns the normal success response.
- **Result:** `{ "reply": { "status": 200, "detail": "OK" } }` (`status` is the number `200`). If the request had no `id`, the server answers with one of its own.

#### `rpc.ping`

Checks that the connection and the server are alive.

- **Parameters:** none.
- **Result:** `{ "ok": true }`.

## HTTP Transport

A client sends a JSON-RPC request as an HTTP `POST` to the
[[ref:Service Endpoint]] URL. The body holds the request and, when a record
data stream is supplied, the raw bytes of that data, so that data of any size
can be streamed without being encoded into JSON.

(`GET` on the same URL returns a short plain-text notice. It is not part of
the protocol.)

### Request Framing

The request's `Content-Type` ****MUST**** be `application/vnd.enbox.dwn-rpc`,
with no parameters. A server compares it without regard to case.

The body has three parts:

```
+--------+---------------------+----------------------------+------------------+
| flags  | envelope length     | envelope                   | data             |
| 1 byte | 4 bytes, big-endian | JSON-RPC request, UTF-8    | to end of body   |
+--------+---------------------+----------------------------+------------------+
```

- **Flags.** `0x00` means **no body stream accompanies the request**. `0x01`
  means **a body stream follows the envelope**. Any other value is invalid.
- **Envelope length.** The length of the envelope in bytes, as an unsigned
  32-bit big-endian integer. It ****MUST**** be at least 1 and at most
  1,048,576 (1 MiB).
- **Envelope.** The JSON-RPC request, as a JSON object in UTF-8.
- **Data.** Present when and only when flags is `0x01`: raw body bytes to the
  end of the body (`descriptor.dataSize` bytes for a `RecordsWrite`). To write
  a complete `0`-byte record on `dwn.processMessage`, a client ****MUST****
  send flags `0x01` followed by `0` bytes.

::: warning Zero-Byte Records (`dataSize: 0`) vs. Dataless Initial Writes
Sending an initial `RecordsWrite` without record data (flags `0x00`, and no
`params.encodedData` on `dwn.applyReplicatedMessage`) causes the node to store
an incomplete ancestry-only skeleton (`isLatestBaseState: false`) even when
`descriptor.dataSize` is `0`. For a newly accepted write, `dwn.processMessage`
returns DWN status `204`, and `dwn.applyReplicatedMessage` returns
`kind: "Applied"` with `ancestryOnly: true`.
:::

With flags `0x00`, a client ****MUST NOT**** send bytes after the envelope. A
server stops reading at the end of the envelope and ****MAY**** reject
trailing bytes already buffered with HTTP `400` and JSON-RPC error `-50400`.

For an otherwise valid new `RecordsWrite`, framing errors, declared-size
rejections, and stream overruns map as follows:

| Condition | HTTP | Response |
|---|---|---|
| Invalid flag, envelope length, UTF-8, JSON, or non-object envelope | `400` | `error.code = -50400` |
| Data supplied and `descriptor.dataSize` exceeds `maxFileSize` | `400` | `error.code = -32602` |
| Stream exceeds `descriptor.dataSize` during `dwn.processMessage` | `200` | `result.reply.status.code = 400` |
| Stream exceeds `descriptor.dataSize` during `dwn.applyReplicatedMessage` | `200` | `result.result.kind = "Invalid"` |

::: example A `RecordsWrite` with Its Data
```http
POST / HTTP/1.1
Host: dwn.example.com
Content-Type: application/vnd.enbox.dwn-rpc

<0x01><4-byte envelope length>{"jsonrpc":"2.0","id":"abc-123","method":"dwn.processMessage","params":{"target":"did:example:alice","message":{...}}}<record data>
```
:::

### HTTP Responses

**A reply with a data stream.** When the node's reply carries record data (a
`RecordsRead`, or a `MessagesRead` of a record with data):

- the response body is the data, with `Content-Type: application/octet-stream`; and
- the JSON-RPC response is in the `dwn-response` header, as ASCII-safe JSON (escaping every character outside printable ASCII `0x20`–`0x7E` as `\uXXXX` per [[spec:RFC8259]]), without the data.

::: example A `RecordsRead` Response
```http
HTTP/1.1 200 OK
Content-Type: application/octet-stream
dwn-response: {"jsonrpc":"2.0","id":"abc-789","result":{"reply":{"status":{"code":200,"detail":"OK"},"entry":{"recordsWrite":{...}}}}}

<record data>
```
:::

**Any other reply.** The response body is the JSON-RPC response, with
`Content-Type: application/json`.

### HTTP Status Codes

| HTTP status | When | Body |
|---|---|---|
| `200` | The server produced a JSON-RPC success, whatever status the node's reply carries | As above |
| `400` | Malformed framing or non-object envelope (`-50400`), or client-side JSON-RPC request/method/parameter errors (`-32600` other than quota/policy, `-32601`, `-32602`) | The JSON-RPC error response |
| `429` | The tenant's rate limit (or a write-policy rate limit) is exceeded | JSON-RPC error `-50429`, with a `Retry-After` header |
| `429` | The caller's own rate limit, by IP address, is exceeded | `{"error":"Rate limit exceeded"}`, with a `Retry-After` header |
| `401`, `403` | [Local Node Profile](#local-node-profile) auth/host failure, or a write-policy rejection carrying a JSON-RPC error (`-50401` / `-32600`) | Plain error under Local Node Profile, or the JSON-RPC error response |
| `500` (or policy `4xx`/`5xx`) | Quota rejection (`-32600`), non-local `includeMaterializationConfirmation` (`-50403`), unexpected server error (`-32603`), or another server write-policy rejection | The JSON-RPC error response |

Check for plain-JSON `429` (per-IP) and local-node `401`/`403` before parsing
a JSON-RPC envelope. On JSON-RPC success, read the outcome from
`result.reply.status` (`dwn.processMessage`), `result.result`
(`dwn.applyReplicatedMessage`), or `result.ok` (`rpc.ping`).

### CORS

A public server answers every route, except administrative ones, with:

| Header | Value |
|---|---|
| `Access-Control-Allow-Origin` | `*` |
| `Access-Control-Allow-Methods` | `GET, POST, OPTIONS` |
| `Access-Control-Allow-Headers` | `*` |
| `Access-Control-Expose-Headers` | `dwn-response` |
| `Access-Control-Max-Age` | `86400` |

and answers `OPTIONS` with `204`. A [[ref:Local Node]] is stricter; see
[Local Node Profile](#local-node-profile).

## WebSocket Transport

A WebSocket connection carries the same JSON-RPC messages. It exists for
[[ref:Subscriptions]], which need the server to send messages of its own
accord. A client ****MAY**** also send non-streaming requests and `RecordsRead`
requests on an open connection (see [`dwn.processMessage`](#dwnprocessmessage)).

### Connecting

A client opens a WebSocket at the [[ref:Service Endpoint]] URL, with the
scheme changed to `wss:` (or `ws:` for `http:`). A client ****SHOULD**** first
check that the server's `GET /info` reports `webSocketSupport: true`.

### Frames

Each WebSocket message is one JSON-RPC request or response, as JSON text.

- A server accepts frames up to `ceil(maxFileSize / 3) * 4 + 65,536` bytes:
  room for the largest record it accepts, base64url-encoded, plus the rest of
  the request.
- A server answers an empty frame, invalid JSON, or a non-object JSON value
  with error `-50400` and an `id` of its own choosing, since it could not read
  the request's.

### Carrying Subscriptions

The DWN specification defines what a subscription delivers: `event`, `eose`,
and `error` messages, in feed order. This section defines how they travel.

#### Opening

```json
{
  "jsonrpc": "2.0",
  "id": "req-1",
  "method": "rpc.subscribe.dwn.processMessage",
  "params": {
    "target": "did:example:alice",
    "message": {
      "descriptor": {
        "interface": "Records",
        "method": "Subscribe",
        "messageTimestamp": "2026-06-01T00:00:00.000000Z",
        "filter": { "module": "https://social.example/modules/feed" }
      },
      "authorization": {
        "signature": {
          "payload": "eyJkZXNjcmlwdG9yQ2lkIjoiYmFmeXJlaXMxbjJvMyJ9",
          "signatures": [
            {
              "protected": "eyJhbGciOiJFZERTQSIsImtpZCI6ImRpZDpleGFtcGxlOmFsaWNlI2tleS0xIn0",
              "signature": "MEUCIQDf1a2b3c4d5e6f7g8h9i0j1k2l3m4n5o6p7q8r9s0t1u2v3w"
            }
          ]
        }
      }
    }
  },
  "subscription": { "id": "sub-1" }
}
```

The response carries the node's reply to the subscribe message. If its status
is not `200`, no subscription was opened.

Two identifiers are in play, and only one matters here. `subscription.id` in
the *request* is chosen by the client; it names the subscription on this
connection, and is what `rpc.ack` and `rpc.subscribe.close` refer to. The
`subscription.id` inside the node's *reply* is the node's own identifier for
the subscription, and the transport does not use it.

When the subscribe message has a `cursor`, stored events can arrive before
the response to the request does. A client ****MUST**** be ready for
subscription messages as soon as it has sent the request.

#### Subscription Messages

The server pushes each subscription message (`event`, `eose`, or `error`) as a
JSON-RPC response whose `id` is the subscription ID and whose
`result.subscription` is the message:

```json
{
  "jsonrpc": "2.0",
  "id": "sub-1",
  "result": {
    "subscription": {
      "type": "event",
      "cursor": {
        "streamId": "8f3a1c2e4b5d6f70",
        "epoch": "6d1e9a8b-7c6d-4e5f-8a9b-0c1d2e3f4a5b",
        "position": "44",
        "messageCid": "bafyreia1b2c3d4e5f6g7h8i9j0k1l2m3n4o5p6q7r8s9t0u1v2w3x4y5z6"
      },
      "event": {
        "message": {
          "recordId": "bafyreia1b2c3d4e5f6g7h8i9j0k1l2m3n4o5p6q7r8s9t0u1v2w3x4y5z6",
          "contextId": "bafyreia1b2c3d4e5f6g7h8i9j0k1l2m3n4o5p6q7r8s9t0u1v2w3x4y5z6",
          "descriptor": {
            "interface": "Records",
            "method": "Write",
            "module": "https://social.example/modules/feed",
            "modulePath": "post",
            "dataCid": "bafkreihdwdcefgh4dqkjv67uzcmw7ojee6xedzdetojuzjevtenxquvyku",
            "dataSize": 13,
            "dataFormat": "text/plain",
            "dateCreated": "2026-06-01T00:00:00.000000Z",
            "messageTimestamp": "2026-06-01T00:00:00.000000Z"
          },
          "authorization": {
            "signature": {
              "payload": "eyJkZXNjcmlwdG9yQ2lkIjoiYmFmeXJlaWExYjJjMyJ9",
              "signatures": [
                {
                  "protected": "eyJhbGciOiJFZERTQSIsImtpZCI6ImRpZDpleGFtcGxlOmFsaWNlI2tleS0xIn0",
                  "signature": "MEUCIQDf1a2b3c4d5e6f7g8h9i0j1k2l3m4n5o6p7q8r9s0t1u2v3w"
                }
              ]
            }
          }
        }
      }
    }
  }
}
```

When a subscription opened with a `cursor` finishes replaying stored events and
switches to live delivery, the server sends an end-of-stored-events (`eose`)
message in the same envelope:

```json
{
  "jsonrpc": "2.0",
  "id": "sub-1",
  "result": {
    "subscription": {
      "type": "eose",
      "cursor": {
        "streamId": "8f3a1c2e4b5d6f70",
        "epoch": "6d1e9a8b-7c6d-4e5f-8a9b-0c1d2e3f4a5b",
        "position": "44",
        "messageCid": "bafyreia1b2c3d4e5f6g7h8i9j0k1l2m3n4o5p6q7r8s9t0u1v2w3x4y5z6"
      }
    }
  }
}
```

A client tells these from ordinary responses by their `id`. It
****MUST NOT**** reuse a subscription ID as a request `id` on the same
connection.

#### Closing

```json
{
  "jsonrpc": "2.0",
  "id": "req-2",
  "method": "rpc.subscribe.close",
  "subscription": { "id": "sub-1" }
}
```

The server stops delivering and releases the subscription. Closing the
connection closes every subscription on it.

### Flow Control

A server limits how many messages a subscription may have outstanding, so
that a slow client cannot make it buffer without bound.

- At most `maxInFlight` messages may be sent and not yet acknowledged. The
  server advertises `maxInFlight` in `GET /info`; the reference server's is 32.
- Further messages wait in a buffer. The reference server holds up to 1000.
- When the buffer is full, the server stops reading from the feed for that
  subscription. If no acknowledgement frees space within 30 seconds, it sends
  an `error` subscription message with code `SubscriptionBufferTimeout` and
  closes the subscription. If the buffer is overrun regardless, it sends
  `SubscriptionBufferOverflow` and closes the subscription:
  ```json
  {
    "jsonrpc": "2.0",
    "id": "sub-1",
    "result": {
      "subscription": {
        "type": "error",
        "cursor": {
          "streamId": "8f3a1c2e4b5d6f70",
          "epoch": "6d1e9a8b-7c6d-4e5f-8a9b-0c1d2e3f4a5b",
          "position": "44",
          "messageCid": "bafyreia1b2c3d4e5f6g7h8i9j0k1l2m3n4o5p6q7r8s9t0u1v2w3x4y5z6"
        },
        "error": {
          "code": "SubscriptionBufferTimeout",
          "detail": "subscription ACKs did not free buffer capacity before the deadline"
        }
      }
    }
  }
  ```
  The `cursor` on a transport `error` message identifies the failed or
  unacknowledged position; a client ****MUST NOT**** advance its durable
  checkpoint or resume cursor to it.

A client acknowledges with `rpc.ack`, passing the `cursor` of a message it
received:

```json
{
  "jsonrpc": "2.0",
  "id": "req-3",
  "method": "rpc.ack",
  "params": {
    "cursor": {
      "streamId": "8f3a1c2e4b5d6f70",
      "epoch": "6d1e9a8b-7c6d-4e5f-8a9b-0c1d2e3f4a5b",
      "position": "44",
      "messageCid": "bafyreia1b2c3d4e5f6g7h8i9j0k1l2m3n4o5p6q7r8s9t0u1v2w3x4y5z6"
    }
  },
  "subscription": { "id": "sub-1" }
}
```

- Both `event` and `eose` messages count, and both ****MUST**** be acknowledged.
- An acknowledgement names one outstanding message by its `cursor`, and covers
  that message and every message sent before it. The server matches on
  `position`, and on `messageCid` when the `cursor` has one. It ignores an
  acknowledgement that names no outstanding message, or whose `streamId` or
  `epoch` differ from those of the oldest outstanding message.
- A client ****MUST**** acknowledge messages in the order they arrived, and
  ****MUST NOT**** acknowledge a message before it has finished handling it.
- An acknowledgement only regulates delivery. It is not a record of progress.
  A client that needs to resume later keeps its own position, and a sync
  client advances its checkpoint only once a message has been admitted to its
  own node.

### Liveness and Reconnection

- **Server.** A server sends a WebSocket `ping` frame every 30 seconds, and
  closes a connection that has not answered with `pong` by the next one.
- **Client.** A client ****SHOULD**** send `rpc.ping` periodically, and treat a
  missing answer as a dead connection. The reference client pings every 30
  seconds and waits 10 seconds for the answer. In a browser, it also pings
  once, with a 5-second wait, whenever the device comes back online or the
  page becomes visible, so that a connection that died while the device slept
  is noticed at once.
- **Reconnecting.** When a connection is lost, every subscription on it is
  gone. A client reconnects, and opens its subscriptions again. The reference
  client waits between attempts with jittered exponential backoff (base 1
  second, cap 30 seconds), and does not try while the device is offline.

A subscription reopened with the `cursor` of the last message the client
handled resumes from there. A sync client does not rely on that: it reopens
its subscriptions without a cursor and covers the gap by querying the feed
(see the [DWN Sync Protocol](https://dwn-sync-spec.pages.dev)).

A server keeps no record of a client between connections. Everything it knows
about a subscription lives and dies with the connection.

## REST Convenience API

A server offers a few `GET` routes for data that anyone may read. Each builds
an unsigned DWN message and returns what the node answers, so they reach
published records, unpublished records readable by `anyone` on point record
reads, and published modules.

Where a read or module route receives status `401` from the node (for example,
an unpublished record or an inactive tenant), it answers `404` with an empty
body rather than `401`.

### Read a Record

```
GET /:did/records/:recordId
GET /:did/read/records/:recordId
```

| Node's reply | HTTP response |
|---|---|
| `200`, with data | `200`. The body is the record's data, with `Content-Type` set to the record's `dataFormat`. The `dwn-response` header holds the `RecordsRead` reply as ASCII-safe JSON (see [HTTP Responses](#http-responses)) |
| `200`, without data | `400`, with an empty body |
| `401` | `404`, with an empty body |
| Any other status (including `404`) | That status, with the reply as a JSON body |

Unlike the header of the same name on the JSON-RPC route, this
`dwn-response` header holds the bare reply, not a JSON-RPC response. A client
****MUST**** ignore any `data` property in it.

### Read a Record by Module Path

```
GET /:did/read/modules/:module/:modulePath
```

- `:module` is the module URI, base64url-encoded.
- `:modulePath` is a module path, and may contain `/`.
- Query parameters of the form `filter.<property>` add to the filter, as for
  [Query Records](#query-records).

The server finds the most recently published record that matches, and answers
as for [Read a Record](#read-a-record). It answers `404` (empty body) if none
matches or if the node answers `401`, `400` if the module path is empty,
`:module` is not valid base64url, or `filter.*` parameters are invalid, and
forwards any other intermediate query status with an empty body.

### Read a Module Definition

```
GET /:did/read/modules/:module
```

`:module` is the module URI, base64url-encoded. Answers `200` with the module's
`ModulesConfigure` message as JSON, `400` if `:module` is not valid base64url,
`404` (empty body) if the module is not installed, not published, or the node
answers `401`, or the node's status with an empty body on other failures.

### List Module Definitions

```
GET /:did/query/modules
```

Answers `200` with a JSON array of the `ModulesConfigure` messages of the
tenant's published modules, `404` (empty body) if the node answers `401`, or
the node's status with an empty body on other failures.

### Query Records

```
GET /:did/query
```

Runs a `RecordsQuery` built from the query parameters. A parameter name is a
path into the query, with `.` between levels:

| Parameter | Meaning |
|---|---|
| `filter.module` | Module URI |
| `filter.modulePath` | Module path |
| `filter.schema` | Schema URI |
| `filter.dataFormat` | Media type |
| `filter.recordId` | Record ID |
| `filter.contextId` | Context ID |
| `filter.tags.<name>` | Value of a string tag |
| `dateSort` | `createdAscending`, `createdDescending`, `publishedAscending`, `publishedDescending`, `updatedAscending`, or `updatedDescending` |

Every value is passed as a string. Properties that are not strings, such as
`pagination.limit`, therefore cannot be set this way; a client that needs
them uses `dwn.processMessage`.

::: example Query Records Request
```
GET /did:example:alice/query?filter.module=https://social.example/modules/feed&filter.modulePath=post&dateSort=publishedDescending
```
:::

The response is `200` with the `RecordsQuery` reply as JSON, whatever status
the reply itself carries; or `400` with `{"error":"Bad Request"}` if the
parameters do not make a valid query.

## Server Information

### `GET /info`

Returns, as JSON, what a client needs to know before it uses a server.

```json
{
  "server": "@enbox/dwn-server",
  "version": "0.1.48",
  "sdkVersion": "0.4.32",
  "url": "https://dwn.example.com",
  "webSocketSupport": true,
  "maxFileSize": 104857600,
  "maxInFlight": 32,
  "registrationRequirements": ["proof-of-work-sha256-v0", "terms-of-service"]
}
```

| Property | Type | Meaning |
|---|---|---|
| `server` | string | ****REQUIRED****. The name of the server software |
| `version` | string | The server's version |
| `sdkVersion` | string | The version of the DWN implementation it runs |
| `url` | string | ****REQUIRED****. The server's own base URL |
| `webSocketSupport` | boolean | ****REQUIRED****. Whether the server accepts WebSocket connections |
| `maxFileSize` | number | ****REQUIRED****. The largest record data the server accepts, in bytes. The reference server's default is 104,857,600 (100 MiB) |
| `maxInFlight` | number | How many subscription messages may be unacknowledged at once (see [Flow Control](#flow-control)). Absent if the server applies no limit |
| `registrationRequirements` | string[] | ****REQUIRED****. Required registration methods (`proof-of-work-sha256-v0`, `terms-of-service`, `provider-auth-v0`, or server-defined extensions); empty if open to all |
| `providerAuth` | object | Present with `provider-auth-v0`: `{ authorizeUrl, tokenUrl, refreshUrl?, managementUrl? }` (see [Provider Authentication](#provider-authentication)) |
| `localNode` | boolean | `true` for a [[ref:Local Node]] |
| `localPairing` | object | Present with `localNode`: `{ pairUrl, pollUrlTemplate }` (see [Pairing](#pairing)) |

A server ****MAY**** include additional top-level properties. A client
****MUST**** verify that the response is a JSON object and ****MUST**** ignore
unknown properties (or preserve them when forwarding or caching).

The reference client caches this document for 15 minutes.

### `GET /health`

Returns `200` with `{"ok": true}` (requires bearer authentication under the
[Local Node Profile](#local-node-profile)).

## Tenant Registration

A server that hosts many tenants ****MAY**** require a DID to register before
it accepts messages for it. `registrationRequirements` in `GET /info` says
what registration takes. A registration route for a requirement the server
does not have answers `404`.

A tenant registers by [submitting](#submitting-a-registration) its DID with
one credential: a proof of work, or a token from an account provider.

A message for a DID that is not an active tenant is not processed. The reply
to `dwn.processMessage` has status `401`, and the outcome of
`dwn.applyReplicatedMessage` is `Deferred`, with the reason `tenant-inactive`.

### Proof of Work

```
GET /registration/proof-of-work
```

```json
{
  "challengeNonce": "4C8F1A2B9D0E3F4A5B6C7D8E9F0A1B2C3D4E5F6A7B8C9D0E1F2A3B4C5D6E7F8A",
  "maximumAllowedHashValue": "00ffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffff"
}
```

The client searches for a `responseNonce`, 64 ASCII hexadecimal characters
(`[0-9a-fA-F]`) of its own choosing, such that

```
SHA-256( challengeNonce || responseNonce || registrationData )
```

read as a 256-bit unsigned integer, is no greater than
`maximumAllowedHashValue`. Concatenate the three inputs verbatim as UTF-8,
preserving case: `challengeNonce` as returned, `responseNonce` as submitted,
and the exact compact JSON text of `registrationData`.

Because the hash covers `registrationData`, a solution cannot be reused for
another DID. It also means the server hashes the JSON as *it* re-serializes
what it received, with the properties in the order they arrived and no
whitespace. A client ****MUST**** therefore send and hash `registrationData`
with compact JSON and no extra whitespace: `{"did":"…","termsOfServiceHash":"…"}`
when the server advertises `terms-of-service`, or `{"did":"…"}` when it does not.

The server changes `challengeNonce` periodically and accepts the previous one
for a while. It adjusts `maximumAllowedHashValue` to the rate at which
solutions arrive. It refuses a `responseNonce` it has seen recently. The
reference server changes the nonce every 10 minutes, and adjusts the
difficulty every 10 seconds toward 10 solutions a minute.

### Terms of Service

```
GET /registration/terms-of-service
```

Returns the terms as plain text. To accept them, a client sends the SHA-256
hash of that text, in lowercase hex, as `registrationData.termsOfServiceHash`.

A tenant is active only while the hash it accepted is the hash of the
server's current terms. When the terms change, the tenant has to register
again. Until it does, the server does not process messages for it.

### Provider Authentication

With `provider-auth-v0`, an account provider vouches for the user instead of
a proof of work. `providerAuth` in `GET /info` gives the provider's URLs.

1. The client sends the user via `GET` to `authorizeUrl`, with the query
   parameters `redirect_uri` and a random `state`.
2. When the user has signed in, the provider returns an authorization `code`
   and the same `state`, normally by redirecting to `redirect_uri`.
3. The client exchanges the code via `POST` to `tokenUrl` with
   `Content-Type: application/json`:
   ```json
   {
     "grantType": "authorization_code",
     "code": "authz_9f8e7d6c5b4a",
     "redirectUri": "https://app.example/auth/callback"
   }
   ```
   and receives:
   ```json
   {
     "registrationToken": "eyJhbGciOiJFUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiJ1c2VyLTEifQ.sig",
     "refreshToken": "rt_3a4b5c6d7e8f9a0b1c2d",
     "expiresIn": 3600,
     "tokenType": "bearer"
   }
   ```
   `refreshToken` and `expiresIn` are optional.
4. If the provider has a `refreshUrl`, the client can get a new token there
   via `POST` with `Content-Type: application/json` and body
   `{ "grantType": "refresh_token", "refreshToken": "rt_3a4b5c6d7e8f9a0b1c2d" }`.

How a server checks a `registrationToken` is its own business. The reference
server can verify it as a JWT, and can also act as a simple provider itself
for development, at `/provider-auth/authorize`, `/provider-auth/token`, and
`/provider-auth/refresh`. Its `authorize` route answers with the JSON object
`{ "code", "state", "redirectUri" }` instead of redirecting.

### Submitting a Registration

```
POST /registration
Content-Type: application/json
```

```json
{
  "registrationData": {"did":"did:jwk:eyJjcnYiOiJFZDI1NTE5Iiwia3R5IjoiT0tQIiwieCI6Ii1nLThSZkhZMjRfUk8zc01MQUFNdFlNeUxXdFJqT0tSbWJtRmNtTmREV00iLCJraWQiOiJMS3BzMVp6V09QektCRnAxOUpIWWs1ZUp3VV9BOHJmazk3ODBVNFFGMWRzIn0","termsOfServiceHash":"722586e8c3ed9581b9446e1bbf8a21d7991fd18ec93889dab47957271422ac1b"},
  "proofOfWork": {
    "challengeNonce": "4C8F1A2B9D0E3F4A5B6C7D8E9F0A1B2C3D4E5F6A7B8C9D0E1F2A3B4C5D6E7F8A",
    "responseNonce": "000000000000000000000000000000000000000000000000000000000000019D"
  }
}
```

or, with a provider's token in place of `proofOfWork`:

```json
{
  "registrationData": {
    "did": "did:example:alice",
    "termsOfServiceHash": "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855"
  },
  "providerAuth": {
    "registrationToken": "eyJhbGciOiJFUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiJ1c2VyLTEifQ.sig"
  }
}
```

- The request body ****MUST**** be a JSON object and ****MUST NOT**** exceed
  65,536 bytes (64 KiB). A larger body is refused with `413`; a missing,
  invalid JSON, or non-object body is refused with `400`.
- If the request has `providerAuth.registrationToken`, the server uses it and
  ignores `proofOfWork`. A request with neither is refused.
- When the server has terms of service, the registration ****MUST**** carry
  their hash, whichever credential is used. A registration by proof of work
  without it is refused. A registration by provider token with a mismatched
  hash is refused with `400`; one omitting the hash is recorded, but the tenant
  is not active (see [Terms of Service](#terms-of-service)).

| Response | Body |
|---|---|
| `200` | `{ "success": true }` |
| `400` | `{ "error": "<detail>" }` for malformed JSON or non-object bodies; `{ "code": "<error code>", "message": "<error code>: <detail>" }` for registration validation errors |
| `413` | `{ "error": "<detail>" }` when the request body exceeds 65,536 bytes |
| `500` | `{ "success": false }` |

## Local Node Profile

A [[ref:Local Node]] is a server that runs on the user's own device, for the
applications on that device. It speaks the same protocol as any other server,
with two additions: it accepts connections only from the device itself, and
it requires every caller to present a token.

The second matters because any web page the user visits can try to reach a
port on `localhost`. A local node therefore gives a token to a web origin only
once the user has approved that origin.

A local node reports `localNode: true` in `GET /info`.

### Loopback Only

- A local node ****MUST**** listen on a loopback address only, and
  ****MUST**** refuse to start otherwise. A loopback host is `localhost`,
  `::1`, or an address in `127.0.0.0/8`.
- It ****MUST**** reject, with `403`, any request or WebSocket upgrade whose
  `Host` header does not name a loopback host. This defeats DNS rebinding, in
  which a hostile page makes its own domain resolve to `127.0.0.1`.

### Authentication

A token is 32 random bytes, base64url-encoded. A server ****MUST**** compare
tokens in constant time.

A caller presents its token as `Authorization: Bearer <token>`. A browser
cannot set that header when it opens a WebSocket, so on a WebSocket upgrade
the token may instead be the query parameter `localNodeToken`.

There are two kinds of token:

- **A token for a web origin**, obtained by [pairing](#pairing). It is valid
  only on requests whose `Origin` header is exactly the origin it was issued
  to.
- **A token for programs on the device**, such as command-line tools. The
  local node writes it to the [[ref:Discovery File]], which only the user can
  read. It is valid only on requests with *no* `Origin` header.

Every route requires a valid token, with these exceptions: `OPTIONS`
requests, `GET /info`, `POST /local/pair`, and `GET /local/pair/:requestId`.
A request without a valid token is answered with `401` and
`{"error":"Unauthorized"}`. WebSocket upgrades always require one.

CORS is narrowed to match. `Access-Control-Allow-Origin` is never `*`: it
repeats the request's `Origin`, with `Vary: Origin`, only for `/info`, for
`/local/pair`, for a pairing request that origin started, and for origins
that are already paired. `Access-Control-Allow-Headers` is
`authorization, content-type`.

### Pairing

Pairing is how a web application gets a token. A local node advertises its
pairing URLs in `GET /info` under `localPairing`:
`{ "pairUrl": "<baseUrl>/local/pair", "pollUrlTemplate": "<baseUrl>/local/pair/{requestId}" }`,
where the client replaces the literal `{requestId}` placeholder with the
percent-encoded `requestId`.

**1. Ask.** The application sends `POST /local/pair` (at `localPairing.pairUrl`).
The body is ignored; the server reads the `Origin` header, which the browser
sets and a page cannot forge.

```json
{
  "requestId": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
  "status": "pending"
}
```

A request without an `http:` or `https:` `Origin` is refused with `400`. A
second request from an origin that already has one pending returns the same
`requestId`. Beyond that, an origin may start at most 5 requests in 60
seconds; more are refused with `429` and `Retry-After`. A request expires
after 5 minutes.

**2. The user decides.** The local node asks the user, in its own interface,
whether to trust the origin. A local node may be configured with origins it
approves without asking.

**3. Poll.** The application polls `GET /local/pair/:requestId` (expanding
`localPairing.pollUrlTemplate`), from the same origin. A poll from any other
origin is answered with `404` (and an empty `:requestId` with `400`).

```json
{
  "status": "approved",
  "origin": "https://app.example",
  "token": "k9M2pQ7vR4xW1zN8bC5dF0hJ3lS6tY9uA2eG4iK7mP0"
}
```

`status` is `pending`, `approved`, `denied`, or `expired`. The response to
`POST /local/pair` always says `pending`, even for an origin approved without
asking, so the application always polls. The `token` is returned **once**, on
the first poll that finds the request approved; later polls omit it. A
request that has been decided can still be polled for 5 minutes.

**4. Check.** An application that already has a token can test it with
`GET /local/status`, which answers
`{ "localNode": true, "origin": "<origin>", "paired": true }` (omitting
`origin` when authenticated with a device-program `localNodeToken`), or `401`
if the token is no longer valid.

A token for an origin stays valid until the user revokes it on the device.
There is no route for revoking one. When a token is revoked, the local node
****MUST**** close every WebSocket connection that was opened with it.

### Finding a Local Node

**The discovery file.** A local node writes `~/.enbox/dwn.json` when it
starts:

```json
{
  "endpoint": "http://127.0.0.1:55500",
  "pid": 12345,
  "capabilities": ["http", "ws"],
  "localNodeToken": "p3Q6rS9tU2vW5xY8zA1bC4dE7fG0hI3jK6lM9nO2pQ5"
}
```

| Property | Type | Meaning |
|---|---|---|
| `endpoint` | string | ****REQUIRED****. The URL the local node listens on |
| `pid` | number | ****REQUIRED****. Its process ID. A reader discards a file that is malformed, or whose process is no longer running |
| `capabilities` | string[] | The transports it offers: `http`, `ws` |
| `localNodeToken` | string | The token for programs on the device |

The file ****MUST**** be readable by the user only. The reference local node
listens on the first free port of `55500` to `55509`, then `3000`, and issues
a new `localNodeToken` each time it starts.

**Programs on the device** read the discovery file, and confirm what they
found by checking that `GET /info` at that endpoint names the server they
expect (the reference client expects `@enbox/dwn-server`). They reload the
file once their local cache expires (10 seconds by default) or is cleared.

**A web application** cannot read the file. At startup it ****MUST NOT****
go looking for a local node by trying ports, because that makes the browser
ask the user for permission to reach the local network. It may only check a
pairing it already has, with `GET /info` and `GET /local/status`. When the
user explicitly asks to connect to a local node, the application may try
`127.0.0.1` on the ports above.

**A desktop application** that runs a local node can register the `dwn://`
URL scheme. Opening `dwn://connect?callback=<encoded URL>` makes it redirect
the browser to
`<callback>#<base64url of {"endpoint":"http://127.0.0.1:<port>"}>`. The page
that receives this ****MUST**** accept the endpoint only if its host is
`127.0.0.1`, `::1`, `localhost`, or a name ending in `.localhost` (note that a
local node's `Host` check accepts only `localhost`, `::1`, or `127.0.0.0/8`, so
desktop apps ****SHOULD**** advertise `127.0.0.1`, `::1`, or `localhost`).

### Local Callers and Synchronization

A sync client that runs beside a local node may ask it, when delivering a
message, whether it actually holds the record's data
(`includeMaterializationConfirmation`; see
[`dwn.applyReplicatedMessage`](#dwnapplyreplicatedmessage)). Only a caller
authenticated under this profile may ask.

The reference local node accepts record data up to 1 GiB, and has
[forwarding and delivery](#server-side-forwarding-and-record-delivery) turned
on.

## Limits

### Rate Limits

| Limit | Applies to | Reference default | When exceeded |
|---|---|---|---|
| Per IP address | HTTP requests, not WebSocket upgrades | 30 a second, bursts of 50 | HTTP `429`, `Retry-After`, `{"error":"Rate limit exceeded"}` |
| Per tenant | Messages for one tenant, on either transport | 20 a second, bursts of 50 | JSON-RPC `-50429` with `data.retryAfterSec`; over HTTP also status `429` and `Retry-After` |
| Per origin | `POST /local/pair` | 5 in 60 seconds | HTTP `429`, `Retry-After` |

### Sizes

- **A JSON-RPC request over HTTP:** at most 1,048,576 bytes (1 MiB) for the
  framed envelope, not counting record data.
- **Record data:** at most `maxFileSize`. When inbound data is supplied on
  `dwn.processMessage` or `dwn.applyReplicatedMessage`, a `RecordsWrite` with
  `descriptor.dataSize > maxFileSize` ****MUST**** be rejected with `-32602`
  (HTTP `400`); dataless metadata updates on existing records are exempt.
  Streamed HTTP data is capped at `min(descriptor.dataSize, maxFileSize)` when
  `descriptor.dataSize` is a non-negative integer (or `maxFileSize` otherwise);
  overruns abort the stream and fail as shown in
  [Request Framing](#request-framing).
- **A registration request (`POST /registration`):** at most 65,536 bytes
  (64 KiB); larger bodies return HTTP `413`.
- **A WebSocket frame:** see [Frames](#frames).
- **Quota:** a server ****MAY**** also limit how much a tenant stores in total
  (see [Error Codes](#error-codes)).

## Security Considerations

- **Transport security.** A server reachable over a network ****SHOULD****
  use TLS (`https:` and `wss:`). A [[ref:Local Node]] may use `http:` and
  `ws:`, since its traffic never leaves the device.
- **The transport is not trusted.** A node verifies every message it is
  given: its signatures, its CIDs, and its authority. Nothing in this
  specification lets a caller skip that, and a server gains no authority over
  a tenant's data by carrying it. Before trusting a reply read directly from a
  remote server without admitting it into a local node, a client ****SHOULD****
  verify the returned JWS signatures, confirm that immutable properties match
  `initialWrite`, confirm that returned entries satisfy the requested filters,
  verify `dataCid` and `dataSize` over any inline `encodedData` or streamed
  bytes, and verify the applicable anonymous access rule:
  - ordinary anonymous queries and subscriptions: entries carry `published: true`;
  - ordinary anonymous point `RecordsRead`: the record carries `published: true`
    or is permitted by an explicit `anyone` `read` rule in its module
    definition (such as a permission revocation);
  - scoped `publicAudience: true` responses: follow the reader verification
    procedure in the [DWN specification](https://dwn-spec.pages.dev#scoped-public-audience-serving).
- **Registration and DID control.** Tenant registration methods
  (`proof-of-work-sha256-v0` and `provider-auth-v0`) gate hosting permission
  and deter abuse; neither proves cryptographic control of
  `registrationData.did`. Authority over a tenant's data comes solely from
  DWN message signatures.
- **Outbound delivery SSRF.** A public server that enables forwarding or
  `$delivery: "direct"` ****SHOULD**** validate resolved DID-document endpoint
  URLs (for example, disallowing loopback, private, and link-local addresses)
  before making outbound requests.
- **Local callback URLs.** A desktop handler for `dwn://connect`
  ****SHOULD**** validate the `callback` URL (for example, requiring `https:`
  or a loopback `http:` origin) before redirecting with the local endpoint.
- **Parsing.** The `dwn-response` header carries JSON from a server, and REST
  query parameters carry property paths from a caller. Both are untrusted
  input. A server ****MUST**** ignore query parameters whose path contains
  `__proto__`, `constructor`, or `prototype`.
- **Error detail.** A server ****SHOULD NOT**** reveal internal detail in
  error messages. A client ****SHOULD**** keep tokens out of its logs,
  including a `localNodeToken` in a WebSocket URL.
- **What an observer sees.** TLS hides the content of messages, but not
  which server a client talks to, when, or how much. Record-level encryption,
  defined in the DWN specification, protects data from the server itself.

## Reference Client Behavior

This section is not normative. It records what the reference client does, as
a starting point for other clients.

- **Timeouts.** An HTTP request times out after 30 seconds, or 300 seconds
  for a `dwn.applyReplicatedMessage` whose declared `descriptor.dataSize` is
  larger than 1 MiB. A WebSocket connection attempt times out after 3 seconds,
  and a request sent over WebSocket after 30.
- **Retries.** Over HTTP, network failures and statuses `408`, `429`, `500`,
  `502`, `503`, and `504` are retried up to 3 times, with jittered
  exponential backoff (base 500 ms, cap 10 s). A `Retry-After` header is
  honored up to 10 s. A `500` that carries a JSON-RPC error the client treats
  as final (see [Error Codes](#error-codes)) is not retried, and neither is a
  request whose body is a stream that cannot be sent twice.
- **Choosing a transport.** Requests go over HTTP by default. When a
  WebSocket connection to the server is already open, small requests that do
  not carry a data stream or request `includeMaterializationConfirmation` may
  be sent over WebSocket instead — including queries, deletes, module
  operations, `RecordsRead` (falling back to HTTP when a `200` reply omits
  `entry.encodedData` or the socket drops unexpectedly), and replicated
  messages whose data is absent or already buffered in memory and sent as
  `encodedData`. `MessagesRead` requests, `RecordsWrite` messages sent with
  `dwn.processMessage`, and streamed payloads use HTTP.

## Conformance Test Vectors

Deterministic JSON test vectors for HTTP binary request framing
(`application/vnd.enbox.dwn-rpc`) and Proof-of-Work registration hashes live in
[`test-vectors/`](https://github.com/enboxorg/dwn-transport-spec/tree/main/test-vectors).

## References

[DWN Specification](https://dwn-spec.pages.dev)
~ Messages, replies, subscriptions, and progress tokens.

[DWN Sync Protocol](https://dwn-sync-spec.pages.dev)
~ Replicated admission and its outcomes, and how a sync client uses this transport.

[Enbox Connect Protocol](https://web5-connect-spec.pages.dev)
~ The relay routes that a server may host under `/connect`.

[JSON-RPC 2.0 Specification](https://www.jsonrpc.org/specification)
~ JSON-RPC Working Group. March 2010.

[[spec]]

[RFC 4648 — The Base16, Base32, and Base64 Data Encodings](https://datatracker.ietf.org/doc/html/rfc4648)
~ S. Josefsson. October 2006.

[RFC 6455 — The WebSocket Protocol](https://datatracker.ietf.org/doc/html/rfc6455)
~ I. Fette, A. Melnikov. December 2011.

[RFC 9110 — HTTP Semantics](https://datatracker.ietf.org/doc/html/rfc9110)
~ R. Fielding, M. Nottingham, J. Reschke. June 2022.
