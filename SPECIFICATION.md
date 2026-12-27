# Byte Data

Identifier: harmod.data-bytes
Version: 0.1.0 (draft)
Normative terms follow BCP 14 and the Harmod Specification Standard.

## Scope

This independently publishable capability defines its own data representation or behavior. It makes no assumptions about the source, the user interface, the recipient, or the application. No other module is required to use it. Refer to the machine-readable contract for its operation schemas.

## Requirements

DATA-BYTES-001: The receive operation accepts canonical Base64 as an explicit representation of arbitrary bytes, including empty data. It MUST preserve decoded bytes exactly and return the supplied representation and optional opaque metadata unchanged. It MUST reject malformed or noncanonical encoding with INVALID_ENCODING or INVALID_INPUT before any acceptance.

DATA-BYTES-002: The module MUST NOT interpret, execute, store, or infer the content or require a filename. It MUST NOT assume who supplied the bytes or where they will be sent. Any transformation or storage is a separate explicitly adopted contract.

DATA-COMMON-001: Implementations MUST declare limits and enforce authorization; reject invalid input or exceeded limits without implying persistence, delivery or processing. Optional metadata is opaque and never grants authority. Use INVALID_INPUT, RESOURCE_LIMIT and ACCESS_DENIED as applicable.

## Integration and conformance

The composition explicitly selects an implementation or adapter if this capability is needed. Merely installing it MUST NOT change other modules. The capability can be used by user-input, other sources, or no source at all. The portable cases are draft requirements, not executed test results. An implementation must pin this specification and demonstrate conformance.
