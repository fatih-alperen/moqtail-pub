---
'relay': minor
'moqtail': minor
---

Keep a completed forwarding stream's FIN-ACK tail out of SSTS depth for one
path minimum RTT. The host timestamps the FIN, and `SwitchingSetManager`
omits that stream while the set has fewer than three open streams. A third
stream disables the grace, so real backlog is never hidden.

`moqtail` exposes the path minimum RTT. The ACK-side stop and every algorithm
are unchanged; this only keeps the healthy handoff overlap from being read as
queue.
