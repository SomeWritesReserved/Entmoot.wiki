## Next/Now
* Handle client-only entities and avoid conflicts with server IDs (map serverID-to-clientID?).
* Have some way for game logic to define what entity a client controls.
* Reduce the amount of bandwidth needed for updates (server and client).
  * Includes both engine side (reducing header, only write entities and components that exist, only use a bit for entity state) and game side (TComponent and TCommandData).
* Components should default themselves instead of using default(T) both when creating for first time and removing.


## Soon
* Need to make sure client and server frame ticks don't drift away from each other.
  * If client tick gets ahead of server tick, nothing is rendered.
* Things to sync between client and server:
  * Max command count, server send rate, client send rate. TCommandData? ComponentsDefinition?
* Network layer needs to handle timeouts/disconnects and measure ping.
* Add back server-side lag compensation.
* Test that prediction errors are smoothed?
* Use SystemCollection in Client.
* Recovering from packet loss takes a long time to smooth back to corrected position (always RenderDelay+1 frames?).
* Verify no garbage is ever created (by at least server).


## Unit Tests
* Interpolation: two-dropped packets.
* Client+Server unit tests (mocked input, verify round trip).
* Duplicate packets.
* Client-side interpolation: new created entities.
* Client-side prediction: changing owned entity.
* Client-side prediction: many dropped packets (more than half of max history).
* Client-side prediction: several mis-predicts.
* Server-side tests: successive dropped packets from client (handling multiple commands).
* Entity: EntityArray enumerator.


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
* Client side prediction needs to handle commands that apply to several owned entities at once (during an owned entity switch).
  * Not sure this is high enough of a use-case.
* Fix kludgy client-side prediction code (copy a single entity from a server snapshot to render snapshot).
  * Not sure if this is really that bad, felt bad when doing it but doesn't look bad now. Sure its more API surface area to worry about but conceptually the logic seems fine.
* Have Entity class expose IsActive with respect to owning EntityArray.
  * Need to safe guard against old references that happen to be the same index coming back alive again?
* Enforce that components are not added/removed on the fly, only changed while an entity is still being added.
* Should entities _not_ reuse IDs to avoid potential networking confusion with destroyed/created entities and interpolation?
  * Maybe have an index for the array and an ID that is never reused.
* ClientConnection shouldn't store OwnedEntity, instead Entities should have an owned component with clientID.
  * Client's will need to be told their ID upon connection.
* Add debugging tools to drop specific packets, reorder, etc.
* Store snapshots every frame of all relevant information: StateSnapshots, what packets are incoming/old, current frame, render frame number, interpolation state, etc.
  * Should then be able to rerun simulation step-by-step to debug.
  * Save to file and replay.
  * Both client and server so can see discrepancies at exact frames.


## Goals
* Events.
* Delta compression.
* Prioritization.