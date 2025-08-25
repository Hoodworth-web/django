# Hermes Messaging App - Database Schema

## 1. Overview

The Hermes messaging app requires a robust local database architecture to support its offline-first functionality. This document outlines the database schema design, focusing on efficient local storage, synchronization capabilities, and security considerations.

The database is designed to:
- Store all messages and conversations locally
- Support offline message composition and delivery
- Enable efficient synchronization when connectivity is restored
- Maintain end-to-end encryption for all stored data
- Optimize for performance and battery life

## 2. Database Technology Selection

### 2.1 Primary Database

**SQLite** is selected as the primary database technology for Hermes due to:
- Cross-platform compatibility (iOS, Android, desktop)
- Efficient storage and query performance
- Transaction support for data integrity
- Small footprint and minimal resource requirements
- Widespread adoption and mature ecosystem

### 2.2 Encryption Layer

**SQLCipher** will be implemented as an encryption layer on top of SQLite to provide:
- Transparent 256-bit AES encryption
- Minimal performance overhead
- Key derivation using PBKDF2
- Support for secure key management

### 2.3 Supplementary Storage

In addition to the primary SQLite database:
- **IndexedDB** will be used for the web version
- **Realm** may be considered for specific mobile optimizations
- **File system storage** for media attachments with encrypted containers

## 3. Schema Design

### 3.1 Core Tables

#### 3.1.1 Users Table

Stores information about the local user and contacts.

```sql
CREATE TABLE users (
    user_id TEXT PRIMARY KEY,
    display_name TEXT NOT NULL,
    avatar_path TEXT,
    phone_number TEXT,
    email TEXT,
    identity_key BLOB NOT NULL,
    signed_pre_key BLOB NOT NULL,
    registration_id INTEGER NOT NULL,
    device_id TEXT NOT NULL,
    created_at INTEGER NOT NULL,
    updated_at INTEGER NOT NULL,
    is_verified INTEGER DEFAULT 0,
    is_blocked INTEGER DEFAULT 0,
    is_local_user INTEGER DEFAULT 0
);
```

#### 3.1.2 Conversations Table

Represents individual and group conversations.

```sql
CREATE TABLE conversations (
    conversation_id TEXT PRIMARY KEY,
    type TEXT NOT NULL CHECK (type IN ('individual', 'group')),
    title TEXT,
    avatar_path TEXT,
    created_at INTEGER NOT NULL,
    updated_at INTEGER NOT NULL,
    last_message_id TEXT,
    unread_count INTEGER DEFAULT 0,
    is_muted INTEGER DEFAULT 0,
    is_archived INTEGER DEFAULT 0,
    is_pinned INTEGER DEFAULT 0,
    custom_color TEXT,
    FOREIGN KEY (last_message_id) REFERENCES messages(message_id)
);
```

#### 3.1.3 Conversation Members Table

Links users to conversations, especially important for group conversations.

```sql
CREATE TABLE conversation_members (
    conversation_id TEXT NOT NULL,
    user_id TEXT NOT NULL,
    role TEXT DEFAULT 'member' CHECK (role IN ('admin', 'member')),
    joined_at INTEGER NOT NULL,
    last_read_message_id TEXT,
    is_active INTEGER DEFAULT 1,
    PRIMARY KEY (conversation_id, user_id),
    FOREIGN KEY (conversation_id) REFERENCES conversations(conversation_id) ON DELETE CASCADE,
    FOREIGN KEY (user_id) REFERENCES users(user_id) ON DELETE CASCADE,
    FOREIGN KEY (last_read_message_id) REFERENCES messages(message_id)
);
```

#### 3.1.4 Messages Table

Stores all messages with their content and metadata.

```sql
CREATE TABLE messages (
    message_id TEXT PRIMARY KEY,
    conversation_id TEXT NOT NULL,
    sender_id TEXT NOT NULL,
    content_type TEXT NOT NULL CHECK (content_type IN ('text', 'image', 'audio', 'video', 'file', 'location', 'contact', 'system')),
    content BLOB,
    encrypted_content BLOB,
    iv BLOB,
    sent_at INTEGER NOT NULL,
    received_at INTEGER,
    read_at INTEGER,
    status TEXT NOT NULL CHECK (status IN ('draft', 'sending', 'sent', 'delivered', 'read', 'failed')),
    is_deleted INTEGER DEFAULT 0,
    delete_at INTEGER,
    reply_to_message_id TEXT,
    forwarded_from_message_id TEXT,
    metadata TEXT, -- JSON string for additional metadata
    local_only INTEGER DEFAULT 0,
    transmission_type TEXT DEFAULT 'internet' CHECK (transmission_type IN ('internet', 'bluetooth', 'wifi_direct', 'mesh')),
    hop_count INTEGER DEFAULT 0,
    FOREIGN KEY (conversation_id) REFERENCES conversations(conversation_id) ON DELETE CASCADE,
    FOREIGN KEY (sender_id) REFERENCES users(user_id),
    FOREIGN KEY (reply_to_message_id) REFERENCES messages(message_id),
    FOREIGN KEY (forwarded_from_message_id) REFERENCES messages(message_id)
);
```

#### 3.1.5 Attachments Table

Stores information about message attachments.

```sql
CREATE TABLE attachments (
    attachment_id TEXT PRIMARY KEY,
    message_id TEXT NOT NULL,
    type TEXT NOT NULL CHECK (type IN ('image', 'audio', 'video', 'file')),
    file_name TEXT NOT NULL,
    mime_type TEXT NOT NULL,
    size INTEGER NOT NULL,
    local_path TEXT,
    remote_url TEXT,
    thumbnail_path TEXT,
    encryption_key BLOB,
    iv BLOB,
    status TEXT NOT NULL CHECK (status IN ('downloading', 'downloaded', 'uploading', 'uploaded', 'failed')),
    created_at INTEGER NOT NULL,
    metadata TEXT, -- JSON string for additional metadata
    FOREIGN KEY (message_id) REFERENCES messages(message_id) ON DELETE CASCADE
);
```

### 3.2 Encryption and Security Tables

#### 3.2.1 Sessions Table

Stores cryptographic session information for Signal Protocol.

```sql
CREATE TABLE sessions (
    address TEXT PRIMARY KEY, -- Combination of user_id and device_id
    session_data BLOB NOT NULL,
    created_at INTEGER NOT NULL,
    updated_at INTEGER NOT NULL
);
```

#### 3.2.2 Pre Keys Table

Stores one-time pre-keys for asynchronous initial message encryption.

```sql
CREATE TABLE pre_keys (
    key_id INTEGER PRIMARY KEY,
    key_data BLOB NOT NULL,
    is_used INTEGER DEFAULT 0,
    created_at INTEGER NOT NULL
);
```

#### 3.2.3 Signed Pre Keys Table

Stores signed pre-keys for the Signal Protocol.

```sql
CREATE TABLE signed_pre_keys (
    key_id INTEGER PRIMARY KEY,
    key_data BLOB NOT NULL,
    signature BLOB NOT NULL,
    created_at INTEGER NOT NULL,
    is_active INTEGER DEFAULT 1
);
```

#### 3.2.4 Identity Keys Table

Stores identity keys of contacts for verification.

```sql
CREATE TABLE identity_keys (
    user_id TEXT PRIMARY KEY,
    identity_key BLOB NOT NULL,
    is_verified INTEGER DEFAULT 0,
    first_seen_at INTEGER NOT NULL,
    last_verified_at INTEGER,
    FOREIGN KEY (user_id) REFERENCES users(user_id) ON DELETE CASCADE
);
```

### 3.3 Offline and Mesh Networking Tables

#### 3.3.1 Message Queue Table

Manages messages waiting to be sent when connectivity is restored.

```sql
CREATE TABLE message_queue (
    queue_id TEXT PRIMARY KEY,
    message_id TEXT NOT NULL,
    recipient_id TEXT NOT NULL,
    priority INTEGER DEFAULT 0,
    retry_count INTEGER DEFAULT 0,
    next_retry_at INTEGER,
    created_at INTEGER NOT NULL,
    transmission_type TEXT DEFAULT 'internet' CHECK (transmission_type IN ('internet', 'bluetooth', 'wifi_direct', 'mesh')),
    FOREIGN KEY (message_id) REFERENCES messages(message_id) ON DELETE CASCADE,
    FOREIGN KEY (recipient_id) REFERENCES users(user_id)
);
```

#### 3.3.2 Mesh Nodes Table

Tracks nearby devices for mesh networking.

```sql
CREATE TABLE mesh_nodes (
    node_id TEXT PRIMARY KEY,
    user_id TEXT,
    device_id TEXT NOT NULL,
    last_seen_at INTEGER NOT NULL,
    signal_strength INTEGER,
    battery_level INTEGER,
    is_relay_capable INTEGER DEFAULT 0,
    hop_distance INTEGER,
    connection_type TEXT CHECK (connection_type IN ('bluetooth', 'wifi_direct')),
    metadata TEXT, -- JSON string for additional metadata
    FOREIGN KEY (user_id) REFERENCES users(user_id)
);
```

#### 3.3.3 Relay Messages Table

Manages messages being relayed through the mesh network.

```sql
CREATE TABLE relay_messages (
    relay_id TEXT PRIMARY KEY,
    message_id TEXT NOT NULL,
    source_node_id TEXT NOT NULL,
    destination_user_id TEXT NOT NULL,
    received_at INTEGER NOT NULL,
    forwarded_at INTEGER,
    ttl INTEGER NOT NULL,
    current_hop_count INTEGER DEFAULT 0,
    status TEXT NOT NULL CHECK (status IN ('received', 'forwarded', 'delivered', 'expired')),
    FOREIGN KEY (message_id) REFERENCES messages(message_id) ON DELETE CASCADE,
    FOREIGN KEY (destination_user_id) REFERENCES users(user_id)
);
```

### 3.4 Synchronization Tables

#### 3.4.1 Sync Status Table

Tracks synchronization status for each conversation.

```sql
CREATE TABLE sync_status (
    conversation_id TEXT NOT NULL,
    last_synced_at INTEGER,
    last_synced_message_id TEXT,
    sync_token TEXT,
    PRIMARY KEY (conversation_id),
    FOREIGN KEY (conversation_id) REFERENCES conversations(conversation_id) ON DELETE CASCADE,
    FOREIGN KEY (last_synced_message_id) REFERENCES messages(message_id)
);
```

#### 3.4.2 Sync Queue Table

Manages changes waiting to be synchronized.

```sql
CREATE TABLE sync_queue (
    queue_id TEXT PRIMARY KEY,
    entity_type TEXT NOT NULL CHECK (entity_type IN ('message', 'conversation', 'user', 'attachment')),
    entity_id TEXT NOT NULL,
    operation TEXT NOT NULL CHECK (operation IN ('create', 'update', 'delete')),
    data TEXT, -- JSON string of changes
    created_at INTEGER NOT NULL,
    retry_count INTEGER DEFAULT 0,
    priority INTEGER DEFAULT 0,
    status TEXT NOT NULL CHECK (status IN ('pending', 'in_progress', 'completed', 'failed'))
);
```

### 3.5 Settings and Preferences Tables

#### 3.5.1 App Settings Table

Stores application-wide settings.

```sql
CREATE TABLE app_settings (
    key TEXT PRIMARY KEY,
    value TEXT NOT NULL,
    updated_at INTEGER NOT NULL
);
```

#### 3.5.2 User Preferences Table

Stores user-specific preferences.

```sql
CREATE TABLE user_preferences (
    preference_id TEXT PRIMARY KEY,
    category TEXT NOT NULL,
    key TEXT NOT NULL,
    value TEXT NOT NULL,
    updated_at INTEGER NOT NULL,
    UNIQUE (category, key)
);
```

## 4. Indexes

Strategic indexes to optimize query performance:

```sql
-- Messages indexes
CREATE INDEX idx_messages_conversation_id ON messages(conversation_id);
CREATE INDEX idx_messages_sender_id ON messages(sender_id);
CREATE INDEX idx_messages_sent_at ON messages(sent_at);
CREATE INDEX idx_messages_status ON messages(status);
CREATE INDEX idx_messages_delete_at ON messages(delete_at) WHERE delete_at IS NOT NULL;

-- Conversations indexes
CREATE INDEX idx_conversations_updated_at ON conversations(updated_at);
CREATE INDEX idx_conversations_pinned ON conversations(is_pinned) WHERE is_pinned = 1;

-- Message queue indexes
CREATE INDEX idx_message_queue_next_retry ON message_queue(next_retry_at);
CREATE INDEX idx_message_queue_priority ON message_queue(priority);

-- Mesh nodes indexes
CREATE INDEX idx_mesh_nodes_last_seen ON mesh_nodes(last_seen_at);
CREATE INDEX idx_mesh_nodes_hop_distance ON mesh_nodes(hop_distance);

-- Sync queue indexes
CREATE INDEX idx_sync_queue_status ON sync_queue(status);
CREATE INDEX idx_sync_queue_priority ON sync_queue(priority);
```

## 5. Data Encryption Strategy

### 5.1 Database-Level Encryption

- Full database encryption using SQLCipher
- Key derived from user password/biometrics using Argon2
- Key stored in secure enclave/keystore when available

### 5.2 Message-Level Encryption

- Double encryption approach:
  1. End-to-end encryption using Signal Protocol (already encrypted when received)
  2. Additional local encryption for stored messages

- Message content encryption:
  - AES-256-GCM for message content
  - Unique key per conversation
  - IV stored with each message

### 5.3 Attachment Encryption

- Separate encryption for attachments
- File-specific keys
- Encrypted container format
- Thumbnails encrypted separately

## 6. Migration Strategy

The database schema is designed to support versioned migrations:

```sql
CREATE TABLE schema_migrations (
    version INTEGER PRIMARY KEY,
    applied_at INTEGER NOT NULL
);
```

Migration approach:
1. Incremental version numbers
2. Transaction-based migrations
3. Backup before migration
4. Ability to rollback to previous version
5. Data validation post-migration

## 7. Performance Considerations

### 7.1 Query Optimization

- Limit result sets for large conversations
- Use pagination for message history
- Implement virtual tables for full-text search
- Use prepared statements for frequent queries

### 7.2 Storage Optimization

- Implement message trimming policies
- Compress message content where appropriate
- Lazy load attachments
- Implement attachment cleanup policies

### 7.3 Battery Impact Minimization

- Batch database operations
- Schedule non-urgent operations
- Optimize transaction usage
- Minimize disk I/O during battery-critical periods

## 8. Sync Conflict Resolution

The database schema includes support for conflict resolution during synchronization:

```sql
CREATE TABLE sync_conflicts (
    conflict_id TEXT PRIMARY KEY,
    entity_type TEXT NOT NULL,
    entity_id TEXT NOT NULL,
    local_version TEXT NOT NULL,
    remote_version TEXT NOT NULL,
    resolved_version TEXT,
    resolution_strategy TEXT,
    created_at INTEGER NOT NULL,
    resolved_at INTEGER,
    status TEXT NOT NULL CHECK (status IN ('pending', 'resolved', 'ignored'))
);
```

Conflict resolution strategies:
1. Last-writer-wins (timestamp-based)
2. Manual resolution for critical conflicts
3. Merge strategy for non-conflicting field updates
4. Version vectors for distributed conflict detection

## 9. Implementation Recommendations

### 9.1 ORM Layer

An Object-Relational Mapping (ORM) layer is recommended to:
- Abstract SQL complexity
- Provide type safety
- Handle migrations
- Implement caching

Recommended technologies:
- **Android**: Room Persistence Library
- **iOS**: Core Data with SQLite store
- **Cross-platform**: SQLite.NET, Drift, or custom ORM

### 9.2 Connection Pooling

- Implement connection pooling for efficient database access
- Separate read and write connections
- Background thread for write operations
- Main thread for read operations

### 9.3 Transaction Management

- Use transactions for related operations
- Implement retry logic for failed transactions
- Optimize transaction size and duration
- Implement deadlock detection and prevention

## 10. Security Recommendations

### 10.1 Key Management

- Secure key derivation from user authentication
- Key rotation policies
- Secure key storage using platform security features
- Biometric authentication integration

### 10.2 Secure Deletion

- Implement secure deletion for expired messages
- Overwrite deleted data
- Vacuum database regularly
- Implement deletion verification

### 10.3 Tamper Detection

- Database integrity verification
- Checksum validation
- Transaction logs
- Anomaly detection

## 11. Backup and Recovery

### 11.1 Backup Strategy

- Encrypted backups
- Incremental backup support
- User-initiated and automatic backups
- Cross-device backup compatibility

### 11.2 Recovery Procedures

- Point-in-time recovery
- Partial restoration options
- Integrity verification during restore
- Conflict resolution during recovery

## 12. Conclusion

This database schema provides a comprehensive foundation for the Hermes messaging app's offline-first functionality. The design prioritizes:

- Local storage efficiency
- End-to-end encryption
- Offline operation
- Efficient synchronization
- Battery optimization
- Cross-platform compatibility

The schema will evolve as the application develops, with careful attention to migration paths and backward compatibility.