# Packet format

## Frame

Every packet is one frame: a 5-byte header followed by the payload. All integers are big-endian.

| Offset | Size | Field         | Meaning                                                    |
| ------ | ---- | ------------- | ---------------------------------------------------------- |
| 0      | 1    | `packetId`    | Packet id (see below)                                      |
| 1      | 4    | `payloadSize` | Payload length in bytes; the header's 5 bytes are not counted |
| 5      | n    | payload       | Exactly `payloadSize` bytes; shorter or longer frames are rejected |

Packet ids of the initialization, heartbeat, write, replication, read and shutdown packets: `Heartbeat` = 1, `HeartbeatAck` = 2, `RequestSendReplica` = 3, `SendReplica` = 4, `SendReplicaAck` = 5, `AskIP` = 6, `AskIPAck` = 7, `RequestFromClient` = 8, `ResponseNodeIp` = 9, `ClientUpload` = 10, `DataNodeSendData` = 11, `ClientRequestAck` = 12, `Notify` = 15, `ClientUploadAck` = 16, `GracefulShutdown` = 17.

An IP address is 4 bytes, one per octet; a port is 2 bytes (`u16`).

## Role codes

The role byte of `Notify`. Any other value, including 0, is rejected.

| Code | Role   |
| ---- | ------ |
| 1    | Master |
| 2    | Data   |
| 3    | DNS    |
| 4    | Client |

## Action codes

The action byte of `RequestFromClient` and `ClientRequestAck`. Any other value is rejected.

| Code | Action |
| ---- | ------ |
| 0    | Read   |
| 1    | Write  |

## File names

A file name is 1–255 UTF-8 bytes. It holds no `/`, `\`, `|` or control character, and is not `.` or `..`.

## Packets

In the payload, if it contains the file name and the binary file at the same time, this 2 information are separated by character `||`.

| packetName         | payloadSize | Payload                                           | Purpose                                                                                                                                                         | From -> To                                                                                                            |
| ------------------ | ----------- | ------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| Heartbeat          | 2           | `<port>`                                          | Check health status of nodes (heartbeat). `<port>` is the port the sender listens on                                                                            | Current Master -> Data node<br>Current Master -> Backup Master<br>Backup Master -> Current Master<br>Front-end -> DFS |
| HeartbeatAck       | n           | `<node_id>`                                       | Heartbeat ACK. A Data node's `<node_id>` is its ASCII `ip:port`; it goes to the Master learned from DNS, not to the TCP sender                                  | Data node -> Current Master<br>Current Master -> Backup Master<br>Backup Master -> Current Master                     |
| RequestSendReplica | n           | `<Data Node IP>` `<port>` `<file name>`           | Current Master asks a Data node holding the file to send a replica to the target Data node. `<Data Node IP>` and `<port>` are the target's address, and `<file name>` is UTF-8 to the end of the payload | Current Master -> Data node                                                                                           |
| SendReplica        | n           | `<file name>` `\|\|` `<binary>`                   | Data node sends a file replica to the target Data node. The first `||` ends the file name, and `<binary>` holds at least one byte                                  | Data node -> Data node                                                                                                |
| SendReplicaAck     | n           | `<file name>`                                     | Data node that stored the replica notifies the Master that the [**_Replication process_**](#replication) of the file is done. The whole payload is the file name; no port is sent | Data node -> Current Master                                                                                           |
| AskIP              | 2           | `<port>`                                          | Ask the IP of the current Master node. The port is the one the sender listens on, so DNS replies there; the sender's IP comes from the socket                  | Data node -> DNS<br>Client -> DNS                                                                                      |
| AskIPAck           | 0 or 6      | `<Master address's IP>` `<Master address's port>` | DNS responses the current Master IP. If Master IP is available, 6 consecutive bytes in payload indicate the IP (4 bytes) and port (2 bytes) of Master. Otherwise, payload is empty (size 0) | DNS -> Data node<br>DNS -> Client                                                                                      |
| RequestFromClient  | n           | `<action>` `<port>` `<file name>`                 | Client asks to read or write a specific file. `<action>` is 1 byte (see [Action codes](#action-codes)), `<port>` is the port the client listens on, and `<file name>` is UTF-8 to the end of the payload | Client -> Current Master                                                                                              |
| ResponseNodeIp     | 0 or 6      | `<Data Node IP>` `<port>`                         | Master replies with the Data node that holds the file or is ready to receive it. An empty payload (size 0) means no node can take it                            | Current Master -> Client                                                                                              |
| ClientUpload       | n           | `<port>` `<file name>` `\|\|` `<binary>`          | Client writes (uploads) the file. `<port>` is the port the client listens on; the first `||` after it ends the file name, and `<binary>` holds at least one byte | Client -> Data node                                                                                                   |
| DataNodeSendData   | n           | `<file name>` `\|\|` `<binary>`                   | Data node sends the file binary to the client. The first `||` ends the UTF-8 file name, and `<binary>` holds at least one byte                                  | Data node -> Client                                                                                                   |
| ClientRequestAck   | n           | `<action>` `<port>` `<file name>`                 | Data node notifies the Master the client's read or write is finished. `<port>` is the port the Data node listens on, and the Master takes its IP from the socket | Data node -> Current Master                                                                                           |
| StateSync          | n           | `<state>`                                         | Current Master node synchronizes its state with the backup Master                                                                                               | Current Master -> Backup Master                                                                                       |
| StateSyncAck       | 0           | []                                                | ACK of state synchronization                                                                                                                                    | Backup Master -> Current Master                                                                                       |
| Notify             | 3           | `<role>` `<port>`                                 | Either of 3 scenarios:<br>i. new Master node notifies to DNS<br>ii. new Data node notifies to current Master <br>iii. new Master notifies to current Master. `<role>` is 1 byte (see [Role codes](#role-codes)), `<port>` is the port the sender listens on; the IP is not sent, the receiver takes it from the socket | Master -> DNS<br>Master -> Master<br>Data node -> Master                                                              |
| ClientUploadAck    | 0           | []                                                | ClientUpload ACK, sent by the Data node that stored the file; the Master never receives uploads                                                                 | Data node -> Client                                                                                                   |
| GracefulShutdown   | 0           | []                                                | Tells a node to stop and exit; the frontend uses it to shut down DFS on mobile. The payload is empty. TypeScript rejects a frame with a payload and finishes started work before exiting; Rust ignores the payload and drops packets still queued to send. See [Graceful shutdown](flows.md#graceful-shutdown) | Frontend -> Master/Data node<br>Frontend -> DNS (TypeScript only)                                                     |
