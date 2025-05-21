# Rule expiry

Problem: a fault is added for a test and nobody removes it. Next day staging
is "slow" and someone loses an hour debugging it.

## Toxiproxy

- Toxics stay until removed. There is no TTL.
- `POST /reset` re-enables all proxies and removes all toxics. Handy between
  tests, but it is global.
- Proxies created through the API live in memory only; a restart clears them
  unless they are loaded from a config file at startup.

So expiry is the caller's job:

- test fixtures that always clean up (`defer`, `finally`, `@AfterEach`)
- reset at the *start* of every test run too, not only at the end. The end
  never runs if the test process gets killed.

## Chaos Mesh

- Most experiments have `duration`, after it the targets are recovered.
- Deleting the object stops the experiment early.
- `Schedule` for repeated runs.

## What I want from any fault rule

- mandatory TTL with a sane maximum (1h?)
- owner / reason field
- list of active rules visible somewhere obvious
- one kill switch that removes everything
