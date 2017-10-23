* Prioritization
  * Favor things that should be on screen, things that are threatening, things that damage.
  * Define relevance to player (based on above) and item's desired update rate (fast moving vs statics, defined by designers).
* Profilers
  * Measure total bandwidth usage for state data, events, commands, etc.
  * Measure total bandwidth usage per individual object and per type/class of object.
* Separate threads for update and render.
  * Rendering can be done while computing the next frame since previous frame is always stored as a snapshot.