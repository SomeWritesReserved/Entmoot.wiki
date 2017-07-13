* Add network simulation stepping on both client and server.
  * Visualizer should show the frame times.
* Add visualization tools to see what frame is being interpolated.
* Add debugging tools to drop specific packets, reorder, etc.
* Last frame of last available thing to interpolate isn't reached (not using all data) if we run out of packets to interpolate.
* Store snapshots every frame of all relevant information: StateSnapshots, what packets are incoming/old, current frame, render frame number, interpolation state, etc.
  * Should then be able to rerun simulation step-by-step to debug.