---
'relay': minor
'moqtail-ssts': minor
'moqtail': minor
---

Delay a forwarding stream's contribution to backpressure depth until half a path
minimum RTT after its header was written. The ACK-side stop is unchanged, so a
queued stream still counts; the delayed start only removes propagation delay
from the interval. This keeps the depth evidence on a long-RTT path from being
inflated by the RTT itself.

`moqtail` exposes the path minimum RTT, `StreamSnapshot` gains a `mature` flag, `SwitchingSetManager` starts a stream's
depth clock on its first write, and `AbrInput::open_streams` and
`open_streams_at_track` count only mature streams; the target-rung guard uses
all streams, including young ones, because they still occupy that rung.
