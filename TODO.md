## Next/Now
* Make Network layer update Game layer.
  * Otherwise consumers needs to care about both layers which is annoying.
* Add clocks to engine and networking.
  * Measure latency/ping.
* Server-side: multiple client commands are applied at once and then updated a single time.
  * Instead the entity could be updated after each command is applied. This is how prediction works. This is important because otherwise getting two commands at once behaves differently from getting two commands over two frames.
    * Example: frame 1 move forward, frame 2 move right. Right now this is a net movement of (1,1) which could clip a corner. If updates were after each command application then it would be (1,0) then (0,1) which would clear a corner.
  * Or CommandData.ApplyToEntity could just update the entity right then and there but would need access to the other systems and the EntityArray.
    * This would replace the need for a dummy component to hold player data and a player movement system and also the ClientPrediction method on systems altogether.
    * See https://github.com/SomeWritesReserved/Entmoot/commit/12c249e98199405c30577deb2602653d3af0c5e0

## Ongoing
* Reduce the amount of bandwidth needed for updates (server and client).
  * Reducing update headers, only use a bit for entity state.
  * Don't send entire component arrays if all are the same. Send single byte to flag which component arrays are sent.
  * StateArray should only serialize enough bytes for capacity (i.e. 1 byte or 2 bytes instead of full 4-byte int).


## Soon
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