# Graceful degradation testing

Short version: a fault injection run is only useful if the expected behaviour
is written down before the run.

## Steps

1. Pick one dependency and write down what the service should do without it:
   cached data, a default value, hide the feature, fail fast with 503?
2. Inject the fault for that dependency only (see [scoped rules](scoped-rules.md)).
3. Check what the user sees, not just "no 500s":
   - response time stays inside the caller's timeout
   - the fallback is actually used
   - errors are logged once, not once per retry
4. Remove the fault and check recovery without a restart: breaker closes,
   pools refill, latency back to normal.

## What usually breaks

- timeout longer than the caller's timeout: the caller gives up first and the
  fallback never runs
- retries multiplying load on a dependency that is already slow
- readiness checks that depend on the broken dependency, so healthy pods get
  taken out of rotation
- the fallback path was never exercised and is broken too

## Faults to start with

| Dependency | Fault | Expected |
|---|---|---|
| cache | down | slower, still works |
| recommendations | latency 2s | page without recommendations |
| payments | abort / 503 | clear error, no double charge |
| database | latency 500ms | which endpoints leave the SLO? |
