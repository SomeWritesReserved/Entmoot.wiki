* Clients will sync their game ticks to the server's ticks. This way all network communications will be consistent: clients can tell the server what frame they are rendering and since those frame IDs match the server's IDs, lag compensation becomes easy.
  * It remains to be seen how this will be affected by latency and jitter.
  * The alternative would be for the client to just keep track of server frame IDs separately and interpolate the IDs.
* The client's render frame is in the past by a certain number of frames so that the client can interpolate between frames for smooth display.
  * How far back the render frame depends on the server's update rate (number of frames between sending state snapshots) and client latency (in number of frames). The formula should be: 2 * TicksBetweenUpdates + TicksOfLatency (TicksBetweenUpdates  is multiplied by two to help with packet loss).
  * There should be some fudge factor padding up but this is probably handled by converting real-world latency (which is measured in milliseconds) and rounding this up to number of tick.
  * This render delay could influence how much client-side predictive error is allowed (in real time).
