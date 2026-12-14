# Ecosystem event boundaries

**Purpose:** explain how SIP-01 interoperates with adjacent Nostr event families without absorbing or redefining their schemas.

SIP-01 has one core responsibility: represent signed observations of public web documents. Other event kinds remain independently specified contracts. An application may consume several of them, but shared discovery does not make their wire formats interchangeable.

## Event-family map

| Kind | Specification / owner | What the event means | SIP-01 / Orbstr relationship |
|---|---|---|---|
| **2003** | [NIP-35](https://github.com/nostr-protocol/nips/blob/master/35.md) | Torrent listing metadata and magnet-construction inputs. | Orbstr may consume NIP-35 listings as one distribution source for AI model or dataset artifacts. Kind 2003 is not an AI-specific schema and must not be redefined as one. |
| **39697** | [SIP-01](../public/spec/SIP-01.md) | A signed web-index observation: an indexer observed a normalized URL and lightweight metadata. | The SIP-01 core event. Its identity (`d`, `u`, `x`) and schema version remain governed only by the SIP-01 specification. |
| **39698** | [SIP-01 companion capability profile](./CAPABILITY-DISCOVERY.md) | A publisher's addressable capability announcement for an agent, tool, model, API, compute provider, dataset or gateway. | Orbstr's companion discovery profile. It is separate from kind 39697 and is not an accepted NIP. |
| **31990** | [NIP-89](https://github.com/nostr-protocol/nips/blob/master/89.md) | Addressable handler information describing an application that handles one or more Nostr event kinds, including supported kinds in `k` tags and optional platform/web links. | Orbstr may inspect it when discovering Nostr application handlers. It is not a general agent capability record and does not replace kind 39698. |
| **31989** | [NIP-89](https://github.com/nostr-protocol/nips/blob/master/89.md) | A user's handler recommendation, pointing to a handler event. | Orbstr may use recommendations as a preference/discovery signal. It is not a capability announcement or proof of trust. |

## Keep the contracts separate

- **Do not overload kind 39697.** A web observation is not a model card, torrent listing, agent manifest, job request or handler announcement.
- **Do not redefine existing NIPs.** Read and validate NIP-35 and NIP-89 according to their own specifications. Treat their optionality and relay support honestly.
- **Keep kind 39698 companion-only.** Its schema, versioning, validation and lifecycle are defined in the capability profile. It does not alter SIP-01's `v: "1"` wire schema.
- **Use explicit references for relationships.** A kind 39697 event may include the documented NIP-01 `a` pointer to a kind 39698 event. That pointer is optional and does not change `d`, `u` or `x`.
- **Discovery is not authorization.** A signed listing proves publication by a key, not endpoint safety, model quality, ownership, permission to invoke, permission to disclose data or permission to pay.
- **Keep execution and payloads elsewhere.** Prompts, credentials, private task inputs, model bytes, execution results and payment state do not belong in public web observations or public capability announcements.

## Orbstr's discovery composition

Orbstr can combine these sources without merging their schemas:

1. **Web discovery:** kind 39697 observations from SIP-01.
2. **Capability discovery:** kind 39698 companion announcements.
3. **Artifact discovery:** kind 2003 NIP-35 torrent listings for artifacts distributed through BitTorrent.
4. **Nostr application routing:** kind 31990 handler information, with kind 31989 recommendations where available.

A client should preserve the source kind and publisher for every result, validate signatures and schema-specific fields, and display provenance. A model discovered through kind 2003 is a torrent-distributed artifact listing; a model endpoint announced in kind 39698 is a provider capability. They are different things and may be linked by application logic, not by changing either event format.

## Allocation and registration status

Kinds 2003, 31989 and 31990 are defined by their respective NIPs. Kinds 39697 and 39698 are SIP-01 project allocations and must be described as draft/unregistered unless and until the relevant upstream registries accept them.

The companion profile's registry check was recorded on **2026-11-17**. Re-check the [NIPs repository](https://github.com/nostr-protocol/nips) and [kind registry](https://github.com/nostr-protocol/registry-of-kinds) before any release or allocation decision. Never imply that an unregistered project allocation is an accepted NIP.

## Non-goals

This event map does not standardize agent invocation, job envelopes, model execution, artifact trust, payments, settlement or reputation. Those require separate specifications and explicit authorization boundaries.
