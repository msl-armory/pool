# Architecture

Pool is one .NET library. It lends out reusable items, takes them back, and creates new ones when it needs them. The [README](README.md) is the full documentation.

## Parts

- **`IPool<TPoolItem>`**: the interface you inject, with two implementations.
  - `Pool<TPoolItem>` caps how many items are leased at once, and a lease waits when all are out.
  - `UnboundedPool<TPoolItem>` never waits, and caps only how many idle items it keeps.
- **`IItemFactory<TPoolItem>`**: creates items. The default resolves them from the service provider.
- **`IPreparationStrategy<TPoolItem>`**: checks that an item is ready when it's leased, and prepares it if not.
- **`Lease<TPoolItem>`**: a disposable wrapper that releases its item once, however often it's disposed.
- **`IPoolFactory<TPoolItem>`**: resolves named pools.
- **`Metrics/`**: `IPoolMetrics`, and its default implementation over `System.Diagnostics.Metrics`.
- **`ServiceCollections/`**: the dependency injection extensions.

## How a bounded lease works

`Pool<TPoolItem>` holds a queue of idle items and a `SemaphoreSlim` with one permit per unit of `MaxSize`.

1. A lease takes a permit, and waits for one if none is free.
2. It dequeues an idle item, disposing any past `IdleTimeout`, or creates one if the queue is empty.
3. It runs the preparation strategy, if there is one. If that fails, the pool disposes the item, returns the permit and rethrows.
4. A release queues the item before it returns the permit, so a waiting lease always finds it.

## Tests and samples

- `tests/Pool.Tests` covers the library. Time comes from a `TimeProvider`, so tests control timeouts without waiting on them.
- `samples/Smtp.Pool` pools SMTP connections. CI builds the sample but doesn't run its tests, which are in `samples/Smtp.Pool.slnx`. The integration tests start a mail server in a container.

## Design decisions

- **[The semaphore is the only gate](docs/notes/semaphoreslim-replaces-pool-lease-rendezvous.md).** Its wait queue is the backlog, so there is no separate list of waiters to fall out of step.
- **The pool doesn't track who holds an item.** Releasing an item twice is the caller's error, as with `ArrayPool<T>`. `Lease<TPoolItem>` prevents it.
- **Eviction is lazy.** An expired item is disposed when a lease meets it. The pool runs no timer.
- **Metrics don't choose an exporter.** The library publishes a meter and doesn't depend on the OpenTelemetry SDK.
