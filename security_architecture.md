# Hermes Security Architecture

## 1. Security Philosophy

Hermes is built on a "privacy by design" philosophy where security and privacy are fundamental, non-optional aspects of the application. The security architecture follows these core principles:

- **Zero Trust**: Assume all networks and intermediaries are potentially compromised
- **Minimal Data Collection**: Only collect and store data essential for functionality
- **Local-First**: Prioritize local storage and processing over cloud-based solutions
- **Open Design**: Use well-vetted, open-source cryptographic protocols and implementations
- **Defense in Depth**: Implement multiple layers of security to protect against various threats

## 2. End-to-End Encryption Implementation

### 2.1 Signal Protocol Integration

Hermes will implement the Signal Protocol (formerly known as the TextSecure Protocol) for end-to-end encryption. This protocol provides:

- **Double Ratchet Algorithm**: Combines the advantages of Diffie-Hellman key exchange and ratcheting encryption
- **Perfect Forward Secrecy (PFS)**: Ensures that session keys are not compromised even if long-term keys are exposed
- **Future Secrecy**: Limits the exposure of encrypted messages if a session key is compromised
- **Asynchronous Communication**: Supports encryption even when recipients are offline

### 2.2 Key Management

#### 2.2.1 Identity Keys
- Each user generates a long-term identity key pair (Ed25519)
- Identity public keys are exchanged during initial contact establishment
- Identity verification through QR codes or safety numbers for enhanced security

#### 2.2.2 Session Keys
- Unique session keys generated for each conversation
- Session keys regularly rotated using the Double Ratchet Algorithm
- Session state maintained locally in secure storage

#### 2.2.3 One-Time Pre-Keys
- Each device generates a set of one-time pre-keys
- Pre-keys enable asynchronous initial message encryption
- New pre-keys generated as existing ones are consumed

### 2.3 Key Exchange Protocol

Hermes will implement the Extended Triple Diffie-Hellman (X3DH) key agreement protocol:

1. **Initial Key Exchange**:
   - Sender retrieves recipient's identity key, signed pre-key, and one-time pre-key
   - Sender generates ephemeral key pair
   - Multiple Diffie-Hellman computations performed to derive a shared secret
   - Shared secret used to derive initial message encryption key

2. **Subsequent Messages**:
   - Double Ratchet Algorithm updates keys with each message
   - Combines Diffie-Hellman ratchet and symmetric-key ratchet
   - Provides forward secrecy and break-in recovery

### 2.4 Message Encryption

- **Content Encryption**: AES-256 in CBC mode with HMAC-SHA256 for message content
- **Metadata Protection**: Minimal metadata stored or transmitted
- **Attachment Encryption**: Large files encrypted with unique keys
- **Group Message Encryption**: Sender encrypts message individually for each recipient

## 3. Offline Security Considerations

### 3.1 Secure Device-to-Device Communication

- **Authentication**: Mutual authentication of devices before message exchange
- **Channel Security**: Encrypted channels for all device-to-device communication
- **Proximity Verification**: Optional proximity verification using distance-bounding protocols
- **Tamper Detection**: Detection of manipulation during message relay

### 3.2 Mesh Network Security

- **Relay Authentication**: Verify authenticity of relay nodes
- **Hop-by-Hop Encryption**: Additional encryption layer for transit protection
- **Anti-Replay Protection**: Prevent message replay attacks in mesh networks
- **TTL Enforcement**: Strict enforcement of message time-to-live

### 3.3 Offline Key Verification

- **Out-of-Band Verification**: QR codes for key verification without internet
- **Trust On First Use (TOFU)**: Record and alert on key changes
- **Local Verification Records**: Store verification status locally

## 4. Local Data Protection

### 4.1 Secure Storage

- **Database Encryption**: SQLCipher or similar for encrypted local database
- **Key Derivation**: Keys derived from user password/biometrics using Argon2
- **Secure Enclaves**: Utilize hardware security modules where available
- **Memory Protection**: Minimize sensitive data in memory, secure memory wiping

### 4.2 Application Security

- **Secure Boot**: Verify application integrity at launch
- **Jailbreak/Root Detection**: Optional detection of compromised devices
- **Screen Security**: Prevent screenshots of sensitive content
- **Clipboard Protection**: Prevent copying of sensitive content

### 4.3 Authentication

- **Local Authentication**: Biometric or PIN-based app access
- **Session Management**: Automatic locking after inactivity
- **Failed Attempt Limiting**: Progressive delays after failed authentication attempts
- **Optional Secondary Password**: Separate password for encrypted database

## 5. Privacy Features

### 5.1 Metadata Minimization

- **No Phone Number Requirement**: Optional use without phone number registration
- **Minimal Contact Information**: Store only necessary contact details
- **No Read Receipts by Default**: Optional feature, disabled by default
- **No Typing Indicators by Default**: Optional feature, disabled by default

### 5.2 Anonymous Communication

- **Temporary Identities**: Support for ephemeral identities
- **No Profile Requirements**: Minimal mandatory profile information
- **Proximity-Based Discovery**: Discover nearby users without revealing identity
- **Anonymous Group Participation**: Join groups without exposing identity to all members

### 5.3 Plausible Deniability

- **Message Deniability**: Impossible to cryptographically prove message authorship
- **Participation Deniability**: Difficult to prove participation in conversations
- **Hidden Messages**: Optional hidden conversations requiring special access

### 5.4 Self-Destructing Messages

- **Client-Side Timers**: Message expiration enforced on device
- **Deletion Verification**: Cryptographic proof of deletion
- **Secure Deletion**: Proper wiping of message data from storage
- **Screenshot Detection**: Alert when screenshots are taken of ephemeral content

## 6. Threat Model and Mitigations

### 6.1 Adversary Capabilities

- **Network Adversaries**: Can observe, modify, delay, or block communications
- **Local Adversaries**: May have temporary physical access to unlocked devices
- **Legal Adversaries**: May compel disclosure through legal processes
- **Platform Adversaries**: Operating system or hardware compromises

### 6.2 Specific Threats and Mitigations

| Threat | Mitigation |
|--------|------------|
| Message interception | End-to-end encryption with forward secrecy |
| Metadata analysis | Minimal metadata, encrypted where possible |
| Compromised server | No sensitive data stored on servers |
| Device seizure | Local encryption, secure deletion, duress passwords |
| Malicious app update | Reproducible builds, update verification |
| Relay node compromise | End-to-end encryption protects content |
| Social engineering | Clear security indicators, education |
| Traffic analysis | Padding, cover traffic (where feasible) |

### 6.3 Out-of-Scope Threats

- **Compromised Device OS**: Cannot fully protect against OS-level compromise
- **Hardware Vulnerabilities**: Limited protection against hardware-level attacks
- **Targeted Malware**: Cannot protect against sophisticated endpoint attacks
- **Physical Coercion**: Limited protection through duress passwords

## 7. Security Testing and Verification

### 7.1 Cryptographic Verification

- **Formal Verification**: Use formally verified cryptographic implementations where possible
- **Algorithm Selection**: Use only well-vetted cryptographic primitives
- **Implementation Testing**: Comprehensive test vectors and edge cases
- **Side-Channel Analysis**: Testing for timing and other side-channel vulnerabilities

### 7.2 Security Auditing

- **Regular Code Audits**: Independent security reviews of codebase
- **Penetration Testing**: Regular penetration testing of the application
- **Bug Bounty Program**: Establish program for responsible disclosure
- **Open Source Review**: Enable community review of security-critical components

### 7.3 Ongoing Security Maintenance

- **Dependency Monitoring**: Track and update dependencies for security issues
- **Vulnerability Management**: Process for addressing discovered vulnerabilities
- **Security Updates**: Rapid deployment of security patches
- **Cryptographic Agility**: Ability to upgrade cryptographic algorithms if weaknesses discovered

## 8. Implementation Recommendations

### 8.1 Cryptographic Libraries

- **libsignal**: Open-source implementation of the Signal Protocol
- **libsodium**: Modern, easy-to-use cryptographic library
- **OpenSSL/BoringSSL**: For TLS and supporting cryptographic operations
- **SQLCipher**: For encrypted local storage

### 8.2 Security-Critical Implementation Details

- Implement secure random number generation with proper entropy sources
- Use constant-time comparison for all security-sensitive comparisons
- Implement secure memory handling for cryptographic operations
- Follow platform security best practices for key storage
- Utilize hardware security features when available (TEE, secure enclaves)

### 8.3 Cross-Platform Considerations

- Maintain consistent security properties across all platforms
- Account for platform-specific security models and limitations
- Implement platform-specific security enhancements where available
- Regular security testing across all supported platforms

## 9. User-Facing Security Features

### 9.1 Security Settings

- Configurable session timeout
- Optional screen security features
- Encryption settings for local storage
- Privacy feature toggles
- Verification status indicators

### 9.2 Security Indicators

- Clear encryption status indicators
- Verification status for contacts
- Secure/insecure transmission indicators
- Message delivery status with security context

### 9.3 Security Education

- In-app security explainers
- Best practice recommendations
- Security feature tutorials
- Threat model explanations for users

## 10. Conclusion

The Hermes security architecture provides comprehensive protection for user communications through multiple layers of security. By implementing the Signal Protocol for end-to-end encryption, focusing on minimal data collection, and prioritizing local data protection, Hermes offers a secure messaging platform that maintains user privacy even in offline scenarios.

The security model is designed to be transparent to users while providing strong protection against a wide range of threats. Regular security audits, open-source components, and ongoing security maintenance will ensure that Hermes remains secure as threats evolve.