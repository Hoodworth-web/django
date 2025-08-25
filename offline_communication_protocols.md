# Offline Communication Protocols Research

## 1. Bluetooth Low Energy (BLE)

### 1.1 Overview
Bluetooth Low Energy (BLE) is a wireless personal area network technology designed for short-range communication with reduced power consumption. It's ideal for Hermes's offline messaging capabilities due to its energy efficiency and widespread availability on modern devices.

### 1.2 Technical Specifications
- **Range**: Typically 10-30 meters (33-98 feet)
- **Data Rate**: 1-2 Mbps (Bluetooth 5.0+)
- **Frequency**: 2.4 GHz ISM band
- **Power Consumption**: 0.01x to 0.5x of classic Bluetooth
- **Latency**: ~3ms (compared to ~100ms for classic Bluetooth)

### 1.3 Implementation Considerations for Hermes

#### 1.3.1 BLE Roles
- **Central Role**: Scans for advertising peripherals and initiates connections
- **Peripheral Role**: Advertises and accepts connections from centrals
- **For Hermes**: Devices will need to alternate between central and peripheral roles to maximize discovery opportunities

#### 1.3.2 GATT Services and Characteristics
- Custom GATT service for Hermes messaging
- Characteristics for:
  - Message content (encrypted)
  - Message metadata
  - Contact discovery
  - Mesh network propagation

#### 1.3.3 BLE Advertising
- Implement extended advertising (Bluetooth 5.0+) for increased data capacity
- Use periodic advertising for regular device discovery
- Include minimal identifiers in advertising packets for privacy

#### 1.3.4 Connection Management
- Implement connection parameter negotiation for optimal battery life
- Use GATT notifications for efficient message delivery
- Implement reconnection strategies for interrupted transfers

#### 1.3.5 Limitations and Mitigations
- **Limited Payload Size**: Implement message chunking and reassembly
- **Discovery Challenges**: Use background scanning with adaptive duty cycling
- **Connection Limits**: Implement connection queuing and prioritization
- **iOS Restrictions**: Work within Apple's background execution constraints

## 2. Wi-Fi Direct

### 2.1 Overview
Wi-Fi Direct allows devices to connect directly without requiring a wireless access point, offering higher bandwidth than BLE but with increased power consumption.

### 2.2 Technical Specifications
- **Range**: Up to 100 meters (328 feet) in optimal conditions
- **Data Rate**: Up to 250 Mbps (802.11n)
- **Frequency**: 2.4 GHz and 5 GHz bands
- **Power Consumption**: Higher than BLE, but more efficient than traditional Wi-Fi infrastructure mode
- **Latency**: ~5-10ms

### 2.3 Implementation Considerations for Hermes

#### 2.3.1 Group Formation
- Implement Group Owner (GO) negotiation
- Optimize GO selection based on battery level and connectivity
- Support Persistent Groups for faster reconnection

#### 2.3.2 Service Discovery
- Use Wi-Fi Direct Service Discovery to advertise Hermes availability
- Implement Bonjour/mDNS for service advertisement and discovery
- Create custom service types for different Hermes functionalities

#### 2.3.3 Connection Management
- Implement power saving protocols
- Support concurrent connections where hardware allows
- Develop fallback mechanisms for devices with limited Wi-Fi Direct support

#### 2.3.4 Data Transfer
- Use TCP/IP over Wi-Fi Direct for reliable message transfer
- Implement UDP for broadcast messages within groups
- Optimize packet size for efficiency

#### 2.3.5 Limitations and Mitigations
- **Battery Drain**: Implement aggressive power management
- **Limited Concurrent Connections**: Use connection scheduling
- **Platform Variations**: Abstract platform-specific implementations
- **User Experience**: Simplify connection process to avoid manual pairing

## 3. Mesh Networking Implementation

### 3.1 Overview
Mesh networking extends the range of device-to-device communication by allowing messages to hop between intermediate devices to reach their destination.

### 3.2 Mesh Topology Options

#### 3.2.1 Full Mesh
- Every node connects to every other node
- Highest redundancy but most resource-intensive
- Suitable for small groups in close proximity

#### 3.2.2 Partial Mesh
- Nodes connect to some but not all other nodes
- Balance between efficiency and redundancy
- Adaptive based on device capabilities and proximity

#### 3.2.3 Hierarchical Mesh
- Nodes organized in a tree-like structure
- More efficient for larger networks
- Requires coordinator nodes with better resources

### 3.3 Message Routing Protocols

#### 3.3.1 Flooding
- Messages propagated to all connected nodes
- Simple but inefficient for large networks
- Can implement TTL (Time To Live) to limit propagation

#### 3.3.2 Optimized Flooding
- Nodes track which messages they've seen
- Prevents infinite message loops
- Still inefficient but more practical than pure flooding

#### 3.3.3 Distance Vector Routing
- Nodes maintain routing tables with "distance" to other nodes
- More efficient but requires more overhead
- Adapts to changing network topology

#### 3.3.4 Geographic Routing
- Uses physical location to make routing decisions
- Requires location services but can be very efficient
- Useful for emergency communication scenarios

### 3.4 Implementation Considerations for Hermes

#### 3.4.1 Protocol Selection
- Use BLE for discovery and small messages
- Switch to Wi-Fi Direct for larger messages or when higher bandwidth is needed
- Implement protocol negotiation between devices

#### 3.4.2 Message Propagation
- Implement store-and-forward mechanism for offline devices
- Prioritize messages based on urgency and age
- Use acknowledgments to confirm delivery

#### 3.4.3 Network Maintenance
- Periodic neighbor discovery
- Adaptive power management based on network activity
- Heartbeat messages to maintain topology information

#### 3.4.4 Security Considerations
- End-to-end encryption for all messages
- Authentication of relay nodes
- Protection against replay and man-in-the-middle attacks

## 4. Protocol Selection Algorithm

### 4.1 Decision Factors
- **Distance**: Use BLE for close range, Wi-Fi Direct for medium range
- **Message Size**: BLE for small messages, Wi-Fi Direct for larger content
- **Battery Status**: Prefer BLE when battery is low
- **Urgency**: Use fastest available protocol for urgent messages
- **Network Conditions**: Adapt based on congestion and reliability

### 4.2 Implementation Approach
- Create a scoring system for each protocol based on current conditions
- Implement a decision tree for protocol selection
- Allow manual override for user preferences
- Learn from successful/failed transmissions to improve future decisions

## 5. Battery Optimization Strategies

### 5.1 Scanning and Advertising
- Implement adaptive scanning intervals based on:
  - Time of day
  - Battery level
  - Historical discovery patterns
  - Movement detection (via accelerometer)
- Use low-duty cycle advertising when battery is low

### 5.2 Connection Management
- Negotiate longer connection intervals when inactive
- Batch transmissions to minimize radio active time
- Implement "quick disconnect" after message delivery

### 5.3 Processing Optimization
- Minimize wake locks
- Optimize cryptographic operations
- Implement efficient serialization/deserialization

### 5.4 User-Configurable Profiles
- Normal mode: Balance between performance and battery life
- Power saving mode: Maximize battery life at cost of responsiveness
- Performance mode: Prioritize message delivery speed
- Emergency mode: Maximize range and reliability

## 6. Cross-Platform Implementation Challenges

### 6.1 iOS Constraints
- Limited background execution time
- Restrictions on BLE advertising in background
- Wi-Fi Direct limitations (uses Apple's Multipeer Connectivity)

### 6.2 Android Considerations
- Fragmentation of BLE implementation across vendors
- Doze mode and battery optimization interference
- Permission model changes across Android versions

### 6.3 Cross-Platform Frameworks
- React Native with native modules for BLE/Wi-Fi Direct
- Flutter with platform channels
- Xamarin with native implementations
- Kotlin Multiplatform with expect/actual implementations

### 6.4 Recommended Approach
- Core networking in native code (Swift/Kotlin)
- Business logic in cross-platform layer
- UI in cross-platform framework with native components where needed
- Extensive testing across device ecosystem

## 7. Testing Methodology

### 7.1 Simulation Testing
- Network simulation with variable conditions
- Battery consumption modeling
- Message propagation testing in virtual mesh networks

### 7.2 Lab Testing
- Controlled environment testing with multiple devices
- Range testing in different environments
- Battery life measurement under various scenarios

### 7.3 Field Testing
- Real-world testing in diverse environments
- Testing in low-connectivity areas
- Disaster scenario simulations

## 8. Conclusion and Recommendations

Based on this research, we recommend implementing a hybrid approach that leverages both BLE and Wi-Fi Direct with an intelligent protocol selection algorithm. The mesh networking implementation should start with optimized flooding for simplicity and evolve to more sophisticated routing as the user base grows.

Key priorities for implementation:
1. Robust BLE implementation with background operation
2. Efficient message chunking and reassembly
3. Battery-aware protocol selection
4. Secure message propagation through mesh networks
5. Cross-platform abstraction layer to handle device-specific limitations

This approach will provide the foundation for Hermes's unique offline-first communication capabilities while maintaining battery efficiency and cross-platform compatibility.