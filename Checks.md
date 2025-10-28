# GS ↔ VS trust pipeline
## Preruntime
Only allow known, authentic game servers (GS) to join; bind them to a session with strict identities and policies.
* GS identity key: GS generates an Ed25519 keypair and GS sends JoinRequest → VS
* VS admission checks: VS verifies the signature and a time window (anti-replay) and (placeholder) an allow-list of sw_hash
* Allowlist GS build: Maintain an allowlist of permitted sw_hash values
* Ephemeral session key: GS also generates an ephemeral key, GS proves ownership of the ephemeral key, VS stores and uses that key for heartbeats 
* JoinAccept ← VS: GS verifies sig_vs using vs_pub which proves to GS “you are talking to the real VS, and here’s your session handle”
* Transport security (QUIC + TLS): GS↔VS traffic over QUIC + TLS.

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
### Heartbeat watchdog / session teardown:
* This is how we revoke a single GS session fast.
### Ephemeral session key usage:
* Heartbeats (and later GS-signed outcomes) are signed with that per-session ephemeral key, not the long-lived GS identity key
### client_binding:
* PlayTicket carries a client_binding field (32 bytes) that will eventually bind a ticket to one specific player/session.
### Root of trust for vs_pub:
* The client must already trust vs_pub (or a set of vs_pub keyed by kid)

# Client ↔ GS Trust Pipeline
## Client ↔ GS Preruntime (session setup / joining a match)
Goal: convince the client “this GS is legit right now.”
* GS forwards latest PlayTicket to the client: client verify sig_vs on the ticket using vs_pub and that this ticket’s session_id will be referenced in all gameplay messages from this GS
   * Client checks: PlayTicket counter is fresh, PlayTicket time window, and client_binding matches what the GS claims
## Client ↔ GS Runtime (authoritative outcomes + player input)
Check that not_before_ms <= now <= not_after_ms (ticket is still fresh).
Goal: both sides produce artifacts that can be audited later if someone cries foul.
* GS → Client authoritative results: GS returns SignedOutcome to the client every tick. Client stores these (or rolling hashes of them)
* Periodic ProtectedReceipt from VS: Every so often (not every tick, but maybe once every N seconds or at match milestones), GS sends VS SignedOutcomes + per-client inputs. VS replies with a short ProtectedReceipt, signed with vs_sk
* Client anti-replay / nonce requirement: prevents replaying old “shoot” packets under a still-valid ticket
* Key ID / rotation: All VS signatures (PlayTicket, ProtectedReceipt) include or reference a small kid
  