# API Reference

Guardyn uses gRPC with Protocol Buffers for all service communication. This document provides an overview of the available APIs.

## API Overview

| Service | Description | Proto File |
|---------|-------------|------------|
| AuthService | Authentication and key management | `auth.proto` |
| MessagingService | Message sending and retrieval | `messaging.proto` |
| PresenceService | Online status and typing indicators | `presence.proto` |
| MediaService | File upload and download | `media.proto` |
| NotificationService | Push notification registration | `notification.proto` |

## Authentication

All authenticated endpoints require a bearer token in the `authorization` metadata:

```
authorization: Bearer <jwt_token>
```

## AuthService

### Register

Register a new user account.

```protobuf
rpc Register(RegisterRequest) returns (RegisterResponse);

message RegisterRequest {
  string phone_or_email = 1;
  string verification_code = 2;
  bytes identity_key_public = 3;
  bytes signed_prekey_public = 4;
  bytes signed_prekey_signature = 5;
  repeated bytes one_time_prekeys = 6;
}

message RegisterResponse {
  string user_id = 1;
  string access_token = 2;
  string refresh_token = 3;
}
```

### Login

Authenticate an existing user.

```protobuf
rpc Login(LoginRequest) returns (LoginResponse);

message LoginRequest {
  string phone_or_email = 1;
  string verification_code = 2;
  bytes device_identity_key = 3;
}

message LoginResponse {
  string user_id = 1;
  string device_id = 2;
  string access_token = 3;
  string refresh_token = 4;
}
```

### GetPrekeyBundle

Fetch a user's prekey bundle for X3DH key exchange.

```protobuf
rpc GetPrekeyBundle(GetPrekeyBundleRequest) returns (PrekeyBundle);

message GetPrekeyBundleRequest {
  string user_id = 1;
  string device_id = 2;  // Optional: specific device
}

message PrekeyBundle {
  bytes identity_key = 1;
  bytes signed_prekey = 2;
  bytes signed_prekey_signature = 3;
  bytes one_time_prekey = 4;  // May be null
  uint32 one_time_prekey_id = 5;
}
```

### RefreshPrekeys

Upload new one-time prekeys.

```protobuf
rpc RefreshPrekeys(RefreshPrekeysRequest) returns (RefreshPrekeysResponse);

message RefreshPrekeysRequest {
  repeated OneTimePrekey prekeys = 1;
}

message OneTimePrekey {
  uint32 id = 1;
  bytes public_key = 2;
}
```

## MessagingService

### SendMessage

Send an encrypted message.

```protobuf
rpc SendMessage(SendMessageRequest) returns (SendMessageResponse);

message SendMessageRequest {
  string recipient_id = 1;
  string recipient_device_id = 2;
  bytes ciphertext = 3;
  MessageType type = 4;
  bytes x3dh_prekey = 5;  // For initial messages
  uint32 one_time_prekey_id = 6;
}

enum MessageType {
  TEXT = 0;
  MEDIA = 1;
  KEY_EXCHANGE = 2;
  RECEIPT = 3;
}

message SendMessageResponse {
  string message_id = 1;
  int64 timestamp = 2;
}
```

### StreamMessages

Receive messages in real-time.

```protobuf
rpc StreamMessages(StreamMessagesRequest) returns (stream EncryptedMessage);

message StreamMessagesRequest {
  int64 since_timestamp = 1;  // Resume from timestamp
}

message EncryptedMessage {
  string message_id = 1;
  string sender_id = 2;
  string sender_device_id = 3;
  bytes ciphertext = 4;
  MessageType type = 5;
  int64 timestamp = 6;
}
```

### GetMessages

Fetch message history.

```protobuf
rpc GetMessages(GetMessagesRequest) returns (GetMessagesResponse);

message GetMessagesRequest {
  string conversation_id = 1;
  int64 before_timestamp = 2;
  int32 limit = 3;
}

message GetMessagesResponse {
  repeated EncryptedMessage messages = 1;
  bool has_more = 2;
}
```

### AcknowledgeMessage

Confirm message receipt.

```protobuf
rpc AcknowledgeMessage(AckRequest) returns (AckResponse);

message AckRequest {
  repeated string message_ids = 1;
  AckType type = 2;
}

enum AckType {
  DELIVERED = 0;
  READ = 1;
}
```

## PresenceService

### UpdatePresence

Update online status.

```protobuf
rpc UpdatePresence(UpdatePresenceRequest) returns (UpdatePresenceResponse);

message UpdatePresenceRequest {
  PresenceStatus status = 1;
  string status_message = 2;  // Optional
}

enum PresenceStatus {
  ONLINE = 0;
  AWAY = 1;
  DO_NOT_DISTURB = 2;
  OFFLINE = 3;
}
```

### StreamPresence

Subscribe to presence updates.

```protobuf
rpc StreamPresence(StreamPresenceRequest) returns (stream PresenceUpdate);

message StreamPresenceRequest {
  repeated string user_ids = 1;
}

message PresenceUpdate {
  string user_id = 1;
  PresenceStatus status = 2;
  int64 last_seen = 3;
}
```

### SendTypingIndicator

Send typing notification.

```protobuf
rpc SendTypingIndicator(TypingRequest) returns (TypingResponse);

message TypingRequest {
  string conversation_id = 1;
  bool is_typing = 2;
}
```

## MediaService

### UploadMedia

Upload encrypted media file.

```protobuf
rpc UploadMedia(stream UploadChunk) returns (UploadMediaResponse);

message UploadChunk {
  oneof data {
    MediaMetadata metadata = 1;
    bytes chunk = 2;
  }
}

message MediaMetadata {
  string filename = 1;
  string mime_type = 2;
  int64 size = 3;
  bytes encryption_key_hash = 4;  // For verification
}

message UploadMediaResponse {
  string media_id = 1;
  string download_url = 2;
}
```

### DownloadMedia

Download encrypted media file.

```protobuf
rpc DownloadMedia(DownloadRequest) returns (stream bytes);

message DownloadRequest {
  string media_id = 1;
}
```

## Error Handling

All services use standard gRPC status codes with additional details:

```protobuf
message ErrorResponse {
  ErrorCode code = 1;
  string message = 2;
  map<string, string> details = 3;
}

enum ErrorCode {
  UNKNOWN = 0;
  INVALID_REQUEST = 1;
  UNAUTHORIZED = 2;
  NOT_FOUND = 3;
  RATE_LIMITED = 4;
  INTERNAL_ERROR = 5;
}
```

## Rate Limits

| Endpoint | Limit |
|----------|-------|
| Register | 3/hour per IP |
| Login | 10/minute per IP |
| SendMessage | 100/minute per user |
| UploadMedia | 10/minute per user |

## Client Libraries

- **Dart/Flutter**: `client/lib/services/`
- **Rust**: `backend/crates/common/`

## Related Pages

- [Architecture Overview](Architecture-Overview)
- [Encryption Architecture](Encryption-Architecture)
- [Getting Started](Getting-Started)
