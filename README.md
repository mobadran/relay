# Relay

**Every network. One experience.**

Relay is an ambitious, Matrix-based communication client that brings multiple messaging networks into one application. Its goal is to make conversations across different services feel coherent without stripping away the features that make each network useful.

Instead of forcing users to switch between apps, Relay aims to provide one clean, consistent interface for their conversations—while preserving network-specific capabilities wherever technically and legally possible.

> **Project status:** Early-stage concept / under active planning. Features described below are goals, not claims of current functionality.

## Vision

Most multi-network messaging clients simplify integrations by exposing only a common subset of features. That can mean losing capabilities users rely on, such as:

- WhatsApp Status updates
- View-once media and messages
- Reactions, replies, edits, and message deletion
- Stickers, polls, and rich media
- Network-specific conversation features

Relay aims to go further: a unified experience with deep integration support and as much feature parity with each connected network as feasible.

The interface should remain simple and consistent, while making network-specific features available when they matter.

## Core principles

- **One interface, multiple networks** — bring conversations together without making users juggle separate applications.
- **Feature depth** — preserve network-specific functionality instead of reducing every service to plain text messaging.
- **Consistency** — use familiar interaction patterns across networks wherever that makes sense.
- **Customization** — let users adapt the layout, appearance, and workflow to their preferences.
- **Interoperability** — build on open protocols and existing ecosystem infrastructure where practical.
- **Privacy and security** — treat credentials, message content, encryption keys, and local data as sensitive by default.

## Planned capabilities

The following are product goals and may change as the project is researched and developed.

### Unified messaging

- Multiple connected networks in one application
- Unified inbox and conversation navigation
- Message history, replies, reactions, and attachments
- Search and conversation organization
- Network-aware rendering for rich and specialized message types

### Deeper network integrations

- WhatsApp features such as Status and view-once media, where supported by a viable integration
- Network-specific message types and interactions
- Clear indication of capabilities and limitations for each connection

### Customization

- Themes and appearance settings
- Configurable navigation and conversation layouts
- Keyboard shortcuts and productivity features
- An extensible architecture for future plugins and integrations

## Technical direction

Relay is planned as a **Matrix-based client**, not a new messaging protocol or a replacement homeserver.

Matrix provides an open communication protocol and client-server ecosystem. Relay intends to use existing Matrix infrastructure and compatible bridges to connect supported networks, rather than reimplementing messaging infrastructure from scratch.

The exact stack and integration architecture are still being evaluated. Candidate technologies include:

- **Matrix Client-Server API / Matrix SDK** for Matrix connectivity
- **React and TypeScript** for the application interface
- **Tauri** for a native desktop application shell
- **Existing Matrix bridges**, including projects in the mautrix ecosystem, for external network integrations

These are current candidates, not finalized implementation commitments.

## Important integration considerations

Not every network exposes the same capabilities, and not every feature can be represented perfectly across protocols. Some integrations may rely on unofficial APIs or reverse-engineered protocols and can be fragile, restricted by platform terms, or subject to account limitations.

Relay will need to evaluate integrations individually, document their limitations, and respect applicable licenses and platform rules. A feature will not be described as supported until it has been implemented and tested.

Relay is an independent, unofficial project. It is not affiliated with, endorsed by, or sponsored by Matrix.org, Meta, WhatsApp, or any other messaging platform.

## Development roadmap

The roadmap is intentionally high-level and will be refined as the architecture is validated.

1. **Research and foundation**
   - Evaluate existing Matrix clients and their licenses
   - Select a suitable codebase or SDK foundation
   - Validate the desktop application architecture

2. **Matrix client MVP**
   - Authentication and account management
   - Room and conversation list
   - Message timeline and sending
   - Synchronization and local persistence

3. **Unified experience**
   - Refined interface and navigation
   - Network-aware message presentation
   - Search, attachments, and common interactions

4. **Customization and extensibility**
   - Themes and layout settings
   - Keyboard shortcuts
   - Plugin and integration boundaries

5. **Deeper network support**
   - Evaluate and improve bridge integrations
   - Add network-specific capabilities incrementally
   - Document feature parity and known limitations

## Contributing

Relay is at an early stage. Contribution guidelines, development setup, architecture documentation, and issue templates will be added once the initial technical foundation is established.

For now, ideas, thoughtful feedback, and research into Matrix clients and bridge capabilities are welcome.

## License

No license has been selected yet. Until a license is added, all rights are reserved by the copyright holder. If Relay incorporates or derives from an existing open-source project, its license and attribution requirements will be respected.
