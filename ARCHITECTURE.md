# System architecture

| Field | Value |
| --- | --- |
| Project | Incodo |
| Version | 0.1.0 |
| Status | Preliminary draft |
| License | CC BY-SA 4.0 |
| Maintainer | Coffeewithoutsugar |

## 1. Overview

The system is designed as a distributed platform consisting of independently operated Nodes connected through a federated Peer-to-Peer network.

Each Node operates within its own administrative domain and may provide different services depending on its configuration and available resources.

## 2. Architectural Principles

- No mandatory central authority.
- Independent Node operation.
- Open and interoperable protocols.
- Separation of network and application layers.
- Optional resource sharing.
- Support for multiple transport environments.
- Extensible service architecture.

## 3. Logical Architecture

### 3.1. Network Layer

Responsible for connectivity between Nodes.

Responsibilities:

- Peer discovery.
- Address discovery.
- IPv4 and IPv6 connectivity.
- NAT traversal.
- Relay connectivity.
- Peer connection management.

### 3.2. Federation Layer

Responsible for communication between administrative domains.

Responsibilities:

- Node authentication.
- Federation relationships.
- Trust policies.
- Cross-Node communication.
- Federation discovery.

### 3.3. Identity Layer

Responsible for cryptographic identities and authentication.

Responsibilities:

- Node identities.
- User identities.
- Key management.
- Identity verification.
- Authentication mechanisms.

### 3.4. Routing Layer

Responsible for communication paths across the network.

Responsibilities:

- Peer connectivity information.
- Path selection.
- Routing policies.
- Failure recovery.
- Multi-hop communication where supported.

### 3.5. Communication Layer

Provides user-facing communication services.

Responsibilities:

- Messaging.
- Communities.
- Presence.
- Voice communication.
- File transfer.

### 3.6. Application Layer

Provides extensible application functionality.

Responsibilities:

- Bots.
- External integrations.
- Application APIs.
- Event subscriptions.
- Third-party services.

### 3.7. Resource Layer

Manages optional infrastructure and resource sharing.

Responsibilities:

- Resource discovery.
- Resource availability.
- Access policies.
- Usage limits.
- Resource allocation.

## 4. Network Connectivity

The architecture is intended to support IPv4 and IPv6 simultaneously.

Possible connectivity methods:

1. Direct IPv4 connections.
2. Direct IPv6 connections.
3. NAT traversal.
4. Relay-based connections.

A Node may advertise multiple connection addresses.

IP addresses are not used as permanent Node identities.

## 5. Node Model

A Node is an independently operated network participant.

A Node may:

- Host communities.
- Connect to other Nodes.
- Provide application services.
- Host bots.
- Provide optional resources.
- Participate in multiple federation relationships.

Not every Node is required to provide every service.

## 6. Federation Model

Federation represents relationships between independently operated Nodes.

Federation does not require a fully connected physical network.

Nodes may establish selected peer relationships and use supported network paths to communicate with other participants.

## 7. Security Boundaries

Each Node maintains its own administrative and security boundaries.

Access to remote services and resources must be governed by authentication, authorization, and explicit permissions.

## 8. Protocol Specifications

Detailed technical behavior is defined in individual RFC documents.

See the [RFC directory](rfcs/README.md).

## 9. Architecture Status

This document describes a preliminary logical architecture.

Specific protocols, algorithms, message formats, and implementation decisions remain subject to research and RFC review.
