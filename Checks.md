# GS ↔ VS trust pipeline
## Preruntime
Only allow known, authentic game servers (GS) to join; bind them to a session with strict identities and policies.
* GS identity key: GS generates an Ed25519 keypair and GS sends JoinRequest → VS
* VS admission checks: VS verifies the signature and a time window (anti-replay) and (placeholder) an allow-list of sw_hash
* Allowlist GS build: Maintain an allowlist of permitted sw_hash values
* Ephemeral session key: GS also generates an ephemeral key, GS proves ownership of the ephemeral key, VS stores and uses that key for heartbeats 
* JoinAccept ← VS: GS verifies sig_vs using vs_pub which proves to GS “you are talking to the real VS, and here’s your session handle”

## Runtime
Detect tampering or liveness loss instantly; ensure protected outcomes are authoritative.
### GS→VS heartbeats every ~2s:
* Heartbeat{session_id, gs_counter, gs_time_ms, receipt_tip, sig_gs}
* VS verifies signature (with the gs_pub from join) and monotonic counter.
* If heartbeats stall → VS closes the session.
### VS→GS PlayTickets every ~2s:
* PlayTicket{counter, time window, prev_hash, sig_vs}
* Designed for client to require fresh, signed tickets; if they stop → client halts.
### Periodic integrity re-check
* Every N heartbeats, GS re-sends: its sw_hash, measurement/attestation blob. If GS binary changed mid-run → kill session
### GS forwarding PlayTicket to clients
* Client learns: “this GS is currently blessed by VS”
### Client must echo proof back to GS
* Every gameplay input from client → GS MUST include: the last PlayTicket (or (ticket_counter, sig_vs)), a per-client tick_id / nonce


# Client ↔ GS authoritative outcomes
Goal: make cheating detectable after the fact, without involving VS on every frame.
* GS returns SignedOutcome to the client every tick: Client stores these (or rolling hashes of them)
* GS periodically batches and asks VS for a ProtectedReceipt
* lightweight kid (key ID) to sigs: Attach which VS signing key was used
  * Lets us rotate vs_sk without breaking old proofs