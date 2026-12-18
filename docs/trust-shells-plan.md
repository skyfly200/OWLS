# OWLS trust shells plan

Date: 2026-12-18. Draft for Skyler review. Belongs in OWLS repo, not PhysNFT.

Simplify layers: safety/venue, stage/artist orchestrated, individual. Crew layer removed per Skyler.
Temporary event certificate + signed session key is core mechanism.

## OWLS trust tiers, added 2026-12-18 voice

Device holds root certificates / trust anchors, verifies offline. Application layers on same cryptographic trust standard.

Priority shells, highest wins display command:
0. Safety / venue emergency, venue root.
1. Stage / core distributor, event root signed by venue/artist.
2. Artist / performer delegate keys, scoped time, zone, effect types.
3. Crew / installation controllers.
4. Individual devices / crowd broadcast, lowest shell, local / ambient effects only.
5. Untrusted / anonymous, ignored or sandbox pattern only.

Event flow offline: stage broadcasts certificate chain + signed session key announcement. Devices verify chain to cached root, or root fingerprint shown at gate / QR / NFC tap to enroll event root. Then lighting frames use fast symmetric MAC / AEAD with session key, sequence counter, timestamp window, priority shell in authenticated header. Periodic signed rekey / revocation broadcast. Individual device broadcasts signed by device key or anonymous rate-limited, cannot override higher shell, spatial falloff.
Conflict rule: higher shell wins, within shell newest sequence / closest anchor / strongest authorized source wins, fade rather than hard cut unless safety.
Revocation offline: short-lived delegate certs, expiry is main mechanism, signed revocation list broadcast by stage.

Priority standard principle: individual can trigger show in non-orchestrated environment. Orchestrated environment operates in unison during orchestration, preempts by shell priority, releases back to non-orchestrated patterns during gaps. No mode switch, just priority + expiry / hold time.
