* Add debugging tools to drop specific packets, reorder, etc.
* Last frame of last available thing to interpolate isn't reached (not using all data) if we run out of packets to interpolate.
* Grab packets to interpolate more intelligently so the packets nearest to the render tick are the ones used.
* Store snapshots every frame of all relevant information: StateSnapshots, what packets are incoming/old, current frame, render frame number, interpolation state, etc.
  * Should then be able to rerun simulation step-by-step to debug.
  * Save to file and replay.
  * Both client and server so can see discrepancies at exact frames.
* Test simulated jitter and packet drop to make sure interpolation always looks good.
* Measure latency between client and server.
  * Can the render frame offset be changed dynamically if latency changes?

* When there are enough dropped packets to cause interpolation loss, when new packets come back in there is a large jump in rendered positions (since interpolation will start in the middle).