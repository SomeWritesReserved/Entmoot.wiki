MTU = 1500 bytes. Strive not to go above this per packet otherwise packets will split.

Most games seem to use about 150-250 Kilobits-per-second.

The following tables shows how many bytes can make up a single update given the targeted bandwidth usage and given update rate.

| | 3.2 Mbps (400,000 bytes) | 3.0 Mbps (375,000 bytes) | 360 Kbps (45,000 bytes) | 240 Kbps (30,000 bytes) | 180 Kbps (22,500 bytes) |
| --- | --- | --- | --- | --- | --- |
| Every 4 ticks (15 updates/sec) | 26,666 | 25,000 | 3000 | 2000 | _1500_ |
| Every 3 ticks (20 updates/sec) | 20,000 | 18,750 | 2250 | _1500_ | 1125 |
| Every 2 ticks (30 updates/sec) | 13,333 | 12,500 | _1500_ | 1000 |  750 |
| Every 1 ticks (60 updates/sec) |  6,666 |  6,250 |  750 |  500 |  375 |