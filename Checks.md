# Preruntime
Only allow known, authentic game servers (GS) to join; bind them to a session with strict identities and policies.
* GS generates an Ed25519 keypair and sends JoinRequest{gs_pub, sw_hash, t, nonce, sig_gs}.
* VS verifies the signature and a time window (anti-replay) and (placeholder) an allow-list of sw_hash.
* VS issues JoinAccept{session_id, …, sig_vs} → session starts.

# Runtime
Detect tampering or liveness loss instantly; ensure protected outcomes are authoritative.
### GS→VS heartbeats every ~2s:
* Heartbeat{session_id, gs_counter, gs_time_ms, receipt_tip, sig_gs}
* VS verifies signature (with the gs_pub from join) and monotonic counter.
* If heartbeats stall → VS closes the session.
### VS→GS PlayTickets every ~2s:
* PlayTicket{counter, time window, prev_hash, sig_vs}
* Designed for client to require fresh, signed tickets; if they stop → client halts.