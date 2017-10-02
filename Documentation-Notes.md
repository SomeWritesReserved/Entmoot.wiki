## The Engine Stack

| Layer | Classes | Notes |
| --- | --- | --- |
| Network Layer | NetworkServer, NetworkClient | This layer handles the actual UDP connections and communication, but does no game updating or simulation. All it does is manage network state and provide the Game layer with way to communicate to connected peers. |
| Game Layer | GameServer, GameClient | This layer handles simulating and updating the game entities, but is agnostic of how it communicates to peers (could be a networked connection or a direct memory stream). |
| Update/Snapshot Layer | EntitySnapshot, ClientCommand | This layer is the data that is sent back and forth between peers as serialized updates, which includes all the State layer information plus metadata about _when_ the snapshot was taken/sent/received. |
| State/Entity Layer | SystemCollection, EntityArray, ComponentArray, TCommandData | The meat and potatoes of the simulation, this layer represents the actual state of the game. ComponentArrays define data that is stored in an EntityArray which is then updated by ISystems. The client's use TCommandData as their request for state changes. |

## Decisions and Explanations
* Clients will sync their game ticks to the server's ticks.
  * This way all network communications will be consistent: clients can tell the server what frame they are rendering and since those frame IDs match the server's IDs, lag compensation becomes easy.
  * It remains to be seen how this will be affected by latency and jitter.
  * The alternative would be for the client to just keep track of server frame IDs separately and interpolate the IDs.
* The client's render frame is delayed by RenderDelay.
  * The client's view is in the past by a certain number of frames so that the client can interpolate between frames for smooth display.
  * How far back the render frame depends on the server's update rate (number of frames between sending state snapshots) and client latency (in number of frames). The formula should be: 2 * TicksBetweenUpdates + TicksOfLatency (TicksBetweenUpdates  is multiplied by two to help with packet loss).
  * There should be some fudge factor padding up but this is probably handled by converting real-world latency (which is measured in milliseconds) and rounding this up to number of tick.
  * This render delay could influence how much client-side predictive error is allowed (in real time).
* Arrived out-of-order packets won't change the active interpolation.
  * For example, if we have received data for and are interpolating between frames 10 and 20, then at frame 12 we receive data for frame 15, the client will continue to interpolate between 10 and 20 even though it could update its interpolation to start interpolating toward 15 and then on to 20.
  * I think this is better since if we are at frame 12 and decide to reinterpolate towards 15 its possible the entities start moving backward which is subjectively "more wrong" than if they were just using the coarser interpolation data of 10 to 20.
    * Consider frame 10 had position 300, frame 15 had position 300, and frame 20 had position 350. At frame twelve we would have interpolated the position to 310. If we decided to reinterpolate upon receiving frame 15's data, then we would interpolate the position from 310 back to 300, thus making it look like the entity traveled backwards for a frame but this was never the case.
    * Its possible that to _not_ reinterpolate has its own broken cases that I can't think of at the moment.
* Server will do lag compensation based on client's sent interpolation frames.
  * Theoretically we could instead be given just the client's tick and know when its interpolating between because we know what we sent, but this doesn't work since packets could be dropped and we don't know what actually made it through.
  * This could be less secure since its another way for the client to lie/cheat and give the server bogus frames to interpolate between.
  * This can be circumvented by making sure the client is sending interpolation frames that were actually sent by the client and are close enough together.