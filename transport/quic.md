# ethp2p QUIC transport for node-to-node connections

This document specifies how execution layer nodes connect to each other over QUIC. For
connections from browsers, see [WebTransport].

## Connection Setup

### TLS Certificate

Both endpoints must present one self-signed TLS certificate with no expiration date. To do
this, the signer should set `notAfter` to `99991231235959Z`, as defined in [RFC 5280].

The subject public key of the certificate is the ML-DSA-44 node key, and it must be signed
by the same key. Both sides verify the public key of the certificate against the hash of
public key in the ENR (see [Node Identity](#node-identity)).

The TLS configuration must include support for the `X25519MLKEM768` key exchange group.

The handshake must negotiate the `ethp2p/1` ALPN token. A server which also accepts
browser connections on the same port can use the ALPN token to distinguish between the two
types of connections.

### Node Identity

Ownership of the ML-DSA key is proven by the TLS handshake.

During the transition period, the "v4" identity scheme is used, i.e. the node ID is still
derived from the secp256k1 key and the ENR (including the ML-DSA public key hash) is
signed by that key. In this case the ENR binds the ML-DSA key to the node ID.

- The client must check that the hash of ML-DSA key is equal to the one in ENR.
- The server does not know the ENR of the client, so it learns the node ID from the
  `record` sent in the `hello` message (see [Hello](#hello)).

Once ENRs use an identity scheme based on the PQ key (see [Post-quantum ENR]), the node
ID is computed by hashing the ML-DSA public key obtained during the TLS handshake.

### Hello

After the QUIC handshake has been completed, the server opens the first bidirectional
stream. Both endpoints must send a `hello` message on this stream. No other messages may
be sent until a Hello is received. Implementations must ignore any additional list
elements in Hello because they may be used by a future version.

    hello = [client-id, capabilities, record, ...]
    capabilities = [cap₁, cap₂, ..., capₙ]

- `client-id` is the client software identity, as a human-readable string
  (e.g. "Ethereum(++)/1.0.0").
- `capabilities` is the list of supported capabilities. Capabilities are strings
  containing a protocol name and version, e.g. `eth/72`.
- `record` is the sender's current ENR.

The receiver must verify the signature of `record`, and must check that the ML-DSA
public-key hash contained in `record` equals the public key hash of the sender's TLS
certificate. If either check fails, the connection is closed.

The capabilities used on the connection are those which appear in both lists. If multiple
versions of the same protocol are shared, only the highest version is used. If no
capability is shared, the connection is closed.

After the `hello` exchange, sub-protocol messages are sent on the same stream, using the
encoding defined in [Sub-Protocol Messaging]. Message IDs are assigned to the shared
capabilities as defined by RLPx, see [Message ID-based Multiplexing].

## Connection Termination

Either endpoint can terminate the connection at any time by closing the QUIC connection.
The application error code of the `CONNECTION_CLOSE` frame carries the [disconnect reason]
as defined by RLPx.

[disconnect reason]: ./rlpx.md#disconnect-0x01
[Message ID-based Multiplexing]: ./rlpx.md#message-id-based-multiplexing
[Post-quantum ENR]: https://github.com/ethereum/network-specs/issues/294
[RFC 5280]: https://www.rfc-editor.org/rfc/rfc5280#section-4.1.2.5
[Sub-Protocol Messaging]: ./webtransport.md#sub-protocol-messaging
[WebTransport]: ./webtransport.md
