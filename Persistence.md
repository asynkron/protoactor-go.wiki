# GAM Persistence

This is a module for Event Sourcing and CQRS style systems.
By embedding an `persistencec.Mixin` into your actors, they gain the capability to store events and snapshots.
They also get automatic recovery by intercepting the `actor.Started` message and initializing the replay of events and snaphosts there.