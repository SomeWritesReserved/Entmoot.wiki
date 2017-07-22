## Next/Now
* Compare client and server states visually for differences.
* Have some way to check for prediction errors and smoothly correct.
  * When there is a client prediction error/desync (which is calculated by the client storing all of its past predicted positions), the client needs to update all the other predicted positions _after_ the desynced tick otherwise the error will continue to compound.

## Soon
* Add debugging tools to drop specific packets, reorder, etc.
* Store snapshots every frame of all relevant information: StateSnapshots, what packets are incoming/old, current frame, render frame number, interpolation state, etc.
  * Should then be able to rerun simulation step-by-step to debug.
  * Save to file and replay.
  * Both client and server so can see discrepancies at exact frames.
* Measure latency between client and server.
  * Can the render frame offset be changed dynamically if latency changes?


## Long Term
* Client commands.
* Prediction.
* Prioritization.