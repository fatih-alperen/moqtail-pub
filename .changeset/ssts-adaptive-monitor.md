---
'relay': minor
'moqtail-ssts': minor
'moqtail': minor
---

Scale the mid-group downshift evidence window with the path's minimum RTT.
One Object is about 33 ms, so the monitor now requires `RTT / 33 ms`
consecutive depth readings, clamped to two through five. A short path keeps
the old two-reading patience; a 200 ms path waits for five. `backpressure.reads`
becomes the operator's floor rather than a fixed count.

`AbrInput` carries `min_rtt_ms`, `TransportConnection` exposes it, and the
backpressure ladder can update its patience without discarding the streak it
has already observed.
