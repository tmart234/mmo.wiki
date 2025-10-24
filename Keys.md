### VS signing key (Ed25519)
* Purpose: Signs PlayTickets and ProtectedReceipts so clients can prove gameplay is valid.
* Files: keys/vs_ed25519.pk8 (private), keys/vs_ed25519.pub (public).
* Who trusts it: Clients and GSs (to verify VS signatures).
* Lifetime: Long-lived but rotatable; attach a kid (key ID) to tickets later.

### Transport TLS certs (QUIC)
* Purpose: Encrypts GS↔VS connections; prevents passive snooping and simple MITM.
* Dev mode: VS generates a self-signed cert every boot (no secrets stored).
* Prod later: Issue certs from a VS CA or SPIFFE/SPIRE, short-lived (≤24h), pinned in GS/client.

### GS identity key (Ed25519)
* Purpose: GS signs JoinRequest and Heartbeats; VS uses this to detect rogue/forged GS messages.
* Files (per GS host): keys/gs_ed25519.pk8 (private), keys/gs_ed25519.pub (public).
* Lifetime: Long-lived per host, but you can rotate (new GS identity) anytime.

### (Optional later) GS mTLS cert (short-lived SVID)
* Lives on: GS (issued by VS CA)
* Used for Transport mTLS VS↔GS
* VS uses public half