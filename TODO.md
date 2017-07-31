## Next/Now
* Compare client and server states visually for differences.
* Should client prediction build off of the most recently received server tick (instead of the current interpolated end frame)? This could mean we correct for errors sooner.
* Client side prediction fails when extrapolation occurs.
* Add a way for the server to tell the client what entity it owns and should predict for.


## Soon
* Unit tests.
  * Packet jitter, recovering from interpolation loss, out of order packets.
  * Client-side prediction errors, changing owned entity.
* Add debugging tools to drop specific packets, reorder, etc.
* Store snapshots every frame of all relevant information: StateSnapshots, what packets are incoming/old, current frame, render frame number, interpolation state, etc.
  * Should then be able to rerun simulation step-by-step to debug.
  * Save to file and replay.
  * Both client and server so can see discrepancies at exact frames.
* Measure latency between client and server.
  * Can the render frame offset be changed dynamically if latency changes?
  * This is needed so the client can know how far back to set the rendered frame.


## Long Term
* Lag compensation.
* Delta compression.
* Events.
* Prioritization.
* Library reorganization.