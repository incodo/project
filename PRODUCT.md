# Product outline

| Field | Value |
| --- | --- |
| Project | Incodo |
| Version | 0.1.0 |
| Status | Draft — scope under discussion |
| License | CC BY-SA 4.0 |

This document collects product areas Incodo may address. It is an outline for discussion, not a feature commitment or a detailed requirements specification. The [product vision](VISION.md) describes the motivation and principles; the [system architecture](ARCHITECTURE.md) describes the current high-level technical model.

## Experience and communication

### Accounts and profiles

The product needs a way for people to establish an identity and present a profile. Account ownership, recovery, identity portability, and the relationship between users and nodes remain to be designed.

### Friends, direct messages, and groups

Private conversations are a core area of the product vision. The exact distinction between contacts, group conversations, and community membership is still open.

### Communities and channels

Communities provide shared spaces for people to organize conversations. Channel types, ownership, moderation, roles, and cross-node behavior require further definition.

### Voice and video

Voice calls, persistent voice spaces, video, and screen sharing are candidate capabilities. Their technical design and initial scope have not been decided.

## Platform capabilities

### Bots and integrations

The product may support bots and third-party integrations. Their permissions, hosting model, APIs, and security boundaries need specification before implementation.

### Federation and nodes

The platform is intended to support communication across independently operated nodes. Federation behavior, discovery, delivery guarantees, and compatibility requirements are described only at a preliminary level in [Federation architecture](FEDERATION.md).

### Privacy and security

Privacy and user control are guiding principles. Concrete requirements for encryption, data retention, metadata, moderation, account recovery, and security review remain open; this document does not claim that these properties have been implemented or fully specified.

## Open product questions

- What is the simplest onboarding path for people who do not operate a node?
- Which communication features belong in an initial usable version?
- How should identity and conversations work when participants use different nodes?
- What privacy and safety guarantees can the system make, and how will they be verified?

These questions should be resolved through product discussion and technical research before this outline is treated as a specification.
