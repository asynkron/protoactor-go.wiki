# GAM Persistence

This is a module for Event Sourcing and CQRS style systems.
By embedding an `persistencec.Mixin` into your actors, they gain the capability to store events and snapshots.
They also get automatic recovery by intercepting the `actor.Started` message and initializing the replay of events and snaphosts there.

## Spawning persistent actors

```go
//Couchbase, bucket "labb", host "localhost", snapshot every 100 events
cb := couchbase_persistence.New("labb", "couchbase://localhost", 100)
props := actor.
	FromProducer(newPersistentActor).
	WithReceivers(persistence.Using(cb)) //<- persistence receive pipeline

pid := actor.Spawn(props)
```