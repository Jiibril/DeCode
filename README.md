# Peer-to-Peer Git

An open protocol for sharing Git repositories directly between peers using portable, magnet-style links.

> **Status:** Design stage. No stable protocol or production-ready implementation exists yet.

## Why

Git is distributed, but most collaboration still depends on centralized hosting platforms.

This project aims to decentralize:

- Repository discovery
- Git object transfer
- Branch updates
- Fork relationships
- Pull requests
- Reviews and comments

The network has no required hosting provider, central account system, or canonical repository server.

## Goals

- Share repositories through small, portable links.
- Use existing Git repositories and objects.
- Transfer only objects a peer does not already have.
- Let every clone become an optional seed.
- Support stable repository identities.
- Support immutable commit and snapshot links.
- Distribute signed branch updates.
- Represent forks, pull requests, and reviews as signed events.
- Allow independent clients, indexers, and communities.
- Keep protocol participation permissionless.

## Non-goals

This project does not aim to:

- Replace Git with a new version-control system.
- Operate a centralized code-hosting platform.
- Require a blockchain, token, or cryptocurrency.
- Guarantee that peers store repositories forever.
- Prevent clients or communities from moderating their own indexes.
- Provide immunity from copyright or other laws.

## Proposed workflow

The command names below describe the intended interface. They are not implemented yet.

Publish an existing repository:

```console
$ p2pgit publish .
Repository published
p2pgit:repo:7bd3f...
```

Share the resulting link anywhere: chat, email, websites, forums, QR codes, or ordinary files.

Clone it from available peers:

```console
$ p2pgit clone p2pgit:repo:7bd3f...
```

Pin an exact commit:

```text
p2pgit:repo:7bd3f...@8a31c...
```

The stable repository link follows valid signed updates. The snapshot link always identifies the same Git commit.

## How it works

```text
┌─────────────────┐
│ Local Git repo  │
└────────┬────────┘
         │ publish
         v
┌─────────────────┐
│ Signed repo ID  │
└────────┬────────┘
         │ announce
         v
┌─────────────────┐
│ Peer discovery  │
│ DHT / direct    │
└───────┬─────────┘
        │
   ┌────┴────┐
   v         v
┌──────┐  ┌──────┐
│Peer A│  │Peer B│
└──────┘  └──────┘
```

### Git objects

Git commits, trees, and file contents remain content-addressed. Changing an object creates a new hash instead of modifying the old object.

Peers verify every received Git object against its expected hash.

### Repository identity

A repository has a stable identity derived from a public key. Its private key signs branch and metadata updates.

A repository identity is separate from any domain, username, or server.

### Signed references

Branches are movable pointers. A signed update might state:

```text
repository: 7bd3f...
branch: main
previous: 81c20...
current: 8a31c...
sequence: 42
signature: ...
```

Peers reject invalid signatures and detect conflicting updates.

### Discovery

Peers may find repositories through:

- Distributed hash tables
- Local network discovery
- Direct peer addresses
- Community bootstrap nodes
- Independent public indexes
- Links exchanged outside the network

No index is authoritative.

### Transfer

Peers request only missing Git objects. Existing objects are reused.

A one-file change does not require distributing another complete repository archive.

## Collaboration model

### Forks

A fork is a new repository identity containing a signed reference to its parent repository and starting commit.

No central service must approve or register it.

### Pull requests

A pull request is a signed event containing:

- Source repository
- Source commit
- Target repository
- Target branch
- Title and description
- Author identity
- Creation timestamp

The target repository may accept, reject, or ignore it.

### Reviews

Reviews and comments are signed events referencing exact commits and paths. Different clients may display, filter, or replicate them differently.

### Merges

A merge creates an ordinary Git commit. The target repository publishes a signed branch update pointing to that commit.

## Availability

The network does not promise permanent storage.

A repository remains available while at least one reachable peer stores and serves its required objects. Users may pin important repositories across several devices or community nodes.

Peers decide what they store and seed.

## Moderation

There is no global repository list and no global delete operation.

Clients and independent indexers may:

- Hide specific repositories
- Maintain local blocklists
- Reject unwanted peer connections
- Filter spam or malicious metadata
- Apply their own community policies

Removing a listing from one index does not delete copies held by other peers.

## Security model

The protocol should protect against:

- Modified or corrupted Git objects
- Forged branch updates
- Repository identity impersonation
- Replay and rollback attacks
- Malicious discovery records
- Peer flooding and spam
- Unauthorized private-repository access
- Metadata tampering

Content hashes prove object integrity. Digital signatures prove who authorized repository updates.

Hashes and signatures do not guarantee availability, legality, safety, or trustworthiness.

## Privacy considerations

Public peer-to-peer transfers can reveal:

- A peer's IP address
- Which repository it requests
- Which objects it stores
- When it joins or leaves a swarm

Privacy transports such as Tor or I2P may become optional adapters. They should not be required by the core Git object format.

## Proposed components

```text
protocol/
  Repository identities
  Signed reference updates
  Collaboration events
  Link encoding

discovery/
  DHT records
  Direct peer exchange
  Bootstrap support

transport/
  Git object negotiation
  Chunk transfer
  Integrity verification

client/
  CLI commands
  Local repository integration
  Seeding and storage policies

indexer/
  Optional repository discovery
  Search
  Community moderation
```

## Roadmap

- [ ] Publish the protocol threat model
- [ ] Define repository and snapshot link formats
- [ ] Define signed repository identities
- [ ] Implement direct peer transfers
- [ ] Implement DHT-based peer discovery
- [ ] Implement signed branch updates
- [ ] Add storage limits and pinning
- [ ] Add fork relationships
- [ ] Add pull-request events
- [ ] Add review and comment events
- [ ] Add private repository encryption
- [ ] Test interoperability between independent clients
- [ ] Complete an external security review

## Design principles

1. **Git remains Git.** Existing repositories and tools continue working.
2. **No canonical host.** A repository identity does not depend on one server.
3. **Immutable data, signed updates.** Objects stay fixed while authorized references move.
4. **Local choice.** Peers choose what they store, trust, display, and block.
5. **Interoperability first.** The protocol matters more than one client.
6. **No hidden permanence.** Users control retention and understand availability limits.
7. **No blockchain requirement.** Consensus across every repository is unnecessary.

## Contributing

The project is currently defining its protocol and threat model.

Useful contributions include:

- Protocol proposals
- Git transport research
- DHT and NAT-traversal experiments
- Cryptographic review
- Abuse-resistance designs
- Privacy analysis
- Cross-platform client prototypes
- Interoperability tests

Open an issue before implementing a major protocol decision. Include the problem, proposed wire format, security consequences, and rejected alternatives.

## Responsible use

This is a general-purpose software-development protocol. Users remain responsible for the repositories they publish and distribute.

Independent client, relay, and index operators should understand the laws that apply in their jurisdictions.

## License

No license has been granted yet. Add an OSI-approved `LICENSE` file before distributing or accepting source-code contributions.
