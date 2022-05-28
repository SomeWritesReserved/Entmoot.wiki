## Next/Now
* Make Network layer update Game layer.
  * Otherwise consumers needs to care about both layers which is annoying.
* Add clocks to engine and networking.
  * Measure latency/ping.
* Graceful disconnect.
* Client-side timeout.

## Optimizations
* EntityArray.EndUpdate is slow. Should only hit the entities added/removed.
* Avoid EntityState? Infer state based on having any components? An entity with no components is assumed gone next update.
* Systems shouldn't iterate over full entityarray, instead iterate over component array that matters to them, should be faster.
* Component.Equals() will be crazy slow for large number of entities. Some kind of hashing instead?
* Serialization should prefer block copying where possible (state arrays).

## Ongoing
* Reduce the amount of bandwidth needed for updates (server and client).
  * Reducing update headers, only use a bit for entity state.
    * The Creating and Removing states are necessary to serialize since they only exist during the course of an Update (and serialization happens after an update).
  * Don't send entire component arrays if all are the same. Send single byte to flag which component arrays are sent.
  * StateArray should only serialize enough bytes for capacity (i.e. 1 byte or 2 bytes instead of full 4-byte int).


## Soon
* When syncing frame ticks on connect, should we take into account latency? If not that means a client's render frame is (latency + render delay) frames behind the server, which changes lag compensation.
* Improve space of serialized bools.
  * When the first bool is encountered, write a byte, future bools would use the remaining bytes.
* Client reconnect (recreate new socket).
* Unit tests for prediction that would fail with additive prediction.
* Events.
* Create client-only entities and avoid conflicts with server IDs (map serverID-to-clientID?).
* Need to make sure client and server frame ticks don't drift away from each other.
  * If client tick gets ahead of server tick, nothing is rendered. Base on time instead of tick number?
  * If client gets ahead, make ticks longer in real time (not simulation time). If client gets behind, make ticks shorter in real time (not simulation time). See [here](https://engineering.riotgames.com/news/determinism-league-legends-unified-clock).
  * This means networking layer needs to be in control of updating the game layer, potentially with different clocks.
* Things to check/enforce between client and server:
  * Max command count, server send rate, client send rate, TCommandData type, ComponentsDefinition type/order.
* Recovering from packet loss takes a long time to smooth back to corrected position (always RenderDelay+1 frames?).


## Game Subsystems
* Rendering
* Animations
* Game loop management
* Player movement
* Collisions
* Ephemeral events
** Audio/sound
** Smell?
** Important visual cues (glinting, explosions)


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


## Goals
* Prioritization.