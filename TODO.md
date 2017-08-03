## Next/Now
* Add a way for the server to tell the client what entity it owns and should predict for.
  * Server should throw away any commands the client sent for a entity it no longer owns, clients should throw away predictions for an entity it no longer owns.
  * This means prediction errors really need to have interpolated corrections.
    * Maybe not, since the previously owned entity will be in the render state, it'll lerp back once its no longer predicted.
* Add max predicted frames without server sync (for packet loss).


## Soon
* Handling arbitrary numbers of entities.
* Handling connecting clients.
* Clean up date usage (remove old packets, be less wasteful, etc.).
* Be more intelligent with grabbing "latest" packets, won't be last in list due to packet loss.
* Unit tests.
  * Packet jitter, recovering from interpolation loss, out of order packets.
  * Client-side prediction errors, changing owned entity.
  * Server-side tests: successive dropped packets from client (handling multiple commands).
* Add debugging tools to drop specific packets, reorder, etc.
* Store snapshots every frame of all relevant information: StateSnapshots, what packets are incoming/old, current frame, render frame number, interpolation state, etc.
  * Should then be able to rerun simulation step-by-step to debug.
  * Save to file and replay.
  * Both client and server so can see discrepancies at exact frames.
* Measure latency between client and server.
  * Can the render frame offset be changed dynamically if latency changes?
  * This is needed so the client can know how far back to set the rendered frame.
* Recovering from packet loss takes a long time to smooth back to corrected position (always RenderDelay+1 frames?).

## Long Term
* Lag compensation.
  * Compare client and server states visually for differences.
* Delta compression.
* Events.
* Prioritization.
* Library reorganization.