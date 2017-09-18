## Next/Now
* Fix kludgy client-side prediction code (copy a single entity from a server snapshot to render snapshot).
* Add client specific details to EntitySnapshot (otherwise serialization is awkwardly adding fields at the beginning).
  * This means EntitySnapshots must be specific to clients or shared somehow.
* Update ClientCommand code paths to match new ServerUpdate codepath refactors.


## Soon
* Create Client+Server unit tests.
* Add unit test for many dropped packet during prediction.
* Make initial entities put inside an EntityManager available immediately on first tick (rather than having to update once to flush pending entities to the real array).
* Have Entity class expose IsActive with respect to owning EntityArray.
  * Need to safe guard against old references that happen to be the same index coming back alive again?
* Client should use EntityManager?
  * Yes but how, it takes over all entities. Have an interpolation system and then prediction system?
  * Both Client and Server should move away from storing StateSnapshots and instead rely on exposed Entities from EntityManager.
* Reserve entity ID 0 (zero) to avoid potential errors since the default Entity ID will be zero?
* Enforce that components are not added/removed on the fly, only changed while an entity is still being added.
* Should entities _not_ reuse IDs to avoid potential networking confusing with destroyed/created entities and interpolation?
  * Maybe have an index for the array and an ID that is never reused.
* ClientConnection shouldn't store OwnedEntity, instead Entities should have an owned component with clientID.
  * Client's will need to be told their ID upon connection.
* Handling connecting new clients.
  * Need to have a handshake protocol before even instantiating Server and Client classes.
  * Tell server client name, tell client its ID, version information, TCommandData check, etc.
  * Client tells server max number of commands it will receive.
* Clean up data usage (remove old packets, be less wasteful, etc.).
* Be more intelligent with grabbing "latest" packets, won't be last in list due to packet loss.
* Add debugging tools to drop specific packets, reorder, etc.
* Store snapshots every frame of all relevant information: StateSnapshots, what packets are incoming/old, current frame, render frame number, interpolation state, etc.
  * Should then be able to rerun simulation step-by-step to debug.
  * Save to file and replay.
  * Both client and server so can see discrepancies at exact frames.
* Measure latency between client and server.
  * Can the render frame offset be changed dynamically if latency changes?
  * This is needed so the client can know how far back to set the rendered frame.
* Recovering from packet loss takes a long time to smooth back to corrected position (always RenderDelay+1 frames?).


## Unit Tests
* Interpolation: two-dropped packets.
* Duplicate packets.
* Client-side prediction: changing owned entity.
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
* Client side prediction needs to handle commands that apply to several owned entities at once (during an owned entity switch).
  * Not sure this is high enough of a use-case.


## Goals
* Delta compression.
* Events.
* Prioritization.
* Library reorganization.