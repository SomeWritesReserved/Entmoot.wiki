## Next/Now
* Disconnecting clients (timeouts and requests).
* Improve client command handling.
  * Try to process commands during Update by storing them when they are read in from the network?
  * Right now its kludgy because systems need to prevent updating the entity twice (once when processed from network update then again during Update). TestGame3D duplicates player physics so its _not_ done during Update (only on network update).
  * Could just have IClientCommandedSystem have a client and server method, where the server method doesn't update movement but the client method does. 


## Ongoing
* Client-side prediction errors should be smoothly corrected.
  * Last thing to do that will make the networking game-ready.
* Reduce the amount of bandwidth needed for updates (server and client).
  * Reducing update headers, only use a bit for entity state.


## Soon
* Handle client-only entities and avoid conflicts with server IDs (map serverID-to-clientID?).
* Need to make sure client and server frame ticks don't drift away from each other.
  * If client tick gets ahead of server tick, nothing is rendered. Base on time instead of tick number?
* Things to sync between client and server:
  * Max command count, server send rate, client send rate, TCommandData type, ComponentsDefinition type/order.
* Network layer needs to measure ping.
* Use SystemCollection in Client.
* Recovering from packet loss takes a long time to smooth back to corrected position (always RenderDelay+1 frames?).
* Lag compensation.
* Events.


## Unit Tests
* Delta Compression: what happens if the client doesn't have the previous snapshot stored.
* Interpolation: two-dropped packets.
* Client+Server unit tests (mocked input, verify round trip).
* Duplicate packets.
* Client-side interpolation: new created entities.
* Client-side prediction: many dropped packets (more than half of max history).
* Server-side tests: successive dropped packets from client (handling multiple commands).


## Shelved
* Client-side prediction errors should be smoothly corrected.
  * Right now predicted entities circumvent interpolation by setting the most recently received update (plus local predicted commands) as the render state for that entity. Instead consider applying predicted commands to the render state.
  * Important for when switching client owned entities, there will be some number of predicted ticks that need to be rolled back. Might not be important for an FPS since the old entity probably won't be rendered anymore.
    * Might not be needed since the previously owned entity will be in the render state, it'll lerp back once its no longer predicted.
  * Important for if there is a prediction limit during packet loss (see below).
* Add max predicted frames without server sync (for packet loss).
  * This definitely feels like the right thing to do so clients aren't running around while disconnected, but it also causes terrible snapping once the packet loss is over and the client recovers. In this case doing full prediction the whole time means the client never even notices the packet loss but with the cap the client will stutter.
  * This can simply be done by doing .Take() on the clientCommandNotAckedByServer foreach.
  * This really needs client side errors to be smoothly corrected (see above).
* Have Entity class expose IsActive with respect to owning EntityArray.
  * Need to safe guard against old references that happen to be the same index coming back alive again?
* Enforce that components are not added/removed on the fly, only changed while an entity is still being added.
  * Why? This should work fine shouldn't it? I guess this is funky with interpolation.
* Should entities _not_ reuse IDs to avoid potential networking confusion with destroyed/created entities and interpolation?
  * Maybe have an index for the array and an ID that is never reused.
* ClientConnection shouldn't store OwnedEntity, instead Entities should have an owned component with clientID.
* Add debugging tools to drop specific packets, reorder, etc.
* Store snapshots every frame of all relevant information: StateSnapshots, what packets are incoming/old, current frame, render frame number, interpolation state, etc.
  * Should then be able to rerun simulation step-by-step to debug.
  * Save to file and replay.
  * Both client and server so can see discrepancies at exact frames.
* Have some way for game logic to define what entity a client controls.
* Unit tests:
  * Client-side prediction: changing owned entity.


## Goals
* Prioritization.