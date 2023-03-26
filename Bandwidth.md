MTU = 1500 bytes. Strive not to go above this per packet otherwise packets will split.

Most games seem to use about 150-250 Kilobits-per-second.

The following tables shows how many bytes can make up a single update given the targeted bandwidth usage and given update rate.

| | 3.2 Mbps (400,000 bytes) | 3.0 Mbps (375,000 bytes) | 360 Kbps (45,000 bytes) | 240 Kbps (30,000 bytes) | 180 Kbps (22,500 bytes) |
| --- | --- | --- | --- | --- | --- |
| Every 4 ticks (15 updates/sec) | 26,666 | 25,000 | 3000 | 2000 | _1500_ |
| Every 3 ticks (20 updates/sec) | 20,000 | 18,750 | 2250 | _1500_ | 1125 |
| Every 2 ticks (30 updates/sec) | 13,333 | 12,500 | _1500_ | 1000 |  750 |
| Every 1 ticks (60 updates/sec) |  6,666 |  6,250 |  750 |  500 |  375 |

### Optimizations

_**This data is old, based on the old "array-based" serialization. The new "entity-based" serialization does not have these fixed overheads. Entity-based serialization is all about how many entities changed and need to be serialized. If that number is zero then zero bytes are sent.**_

This lists the various optimizations that were done and the resulting bytes/second. Each optimization is built off the previous one (unless otherwise noted). These numbers are based on *TestGame3D* data structures:
1. 13 entities with capacity of 30 (4 players and 9 entities).
1. Entities have a single component of 28 bytes (vec3 + quat).
1. Client commands are 10 bytes (int16 + vec2).
1. Server SendRate is every 3 ticks.

| Optimization | Server | Client | Comments |
| --- | --- | --- | --- |
| None | 17760 | 54420 |  |
| Only unacked commands | 17760 | 4020 | Will depend on latency (more latency means more roundtrip time and more unacked commands to send each update) |
| Only send attached components | 8240 | 4020 |  |
| Send cmd every 2nd tick | 8240 | 2610 |  |
| Send smd every 3rd tick | 8240 | 1940 |  |
| Delta compression | 1120 (nothing changing) | 1940 | 56 bytes of overhead for "empty" server update. |
| (Added 2 components here) | 1440 (nothing changing) | 1940 | 72 bytes of overhead (8 bytes per component type) |
| Entity-based serialization| 0 (nothing changing) | 1940 | Entity-based means nothing is sent if nothing changed. When entities change there is a fixed 6-byte overhead for each changed entity. |