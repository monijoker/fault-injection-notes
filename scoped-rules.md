# Scoped rules

"Scoped" = the fault applies to a subset of traffic instead of everything
that goes through.

Why: in a shared environment a global fault breaks everyone's tests.
Scoping keeps the blast radius small.

## Ways to scope

| Scope by | TCP (Toxiproxy) | HTTP level |
|---|---|---|
| Dependency | one proxy per upstream | route / host |
| Endpoint | no | path prefix or exact path |
| Method | no | yes |
| Caller / tenant | separate proxy per caller | header |
| Percentage | toxicity (per connection) | per request |

## Toxiproxy workarounds

- One proxy per (caller, dependency) pair. Works, but the number of proxies
  grows fast and every service needs its own upstream address in config.
- A separate proxy (different port) only used by the test client, e.g.
  `payments` and `payments-chaos` pointing to the same upstream.

## Header based scoping

Nicest option when the injector speaks HTTP: only requests with a specific
header get the fault.

- test traffic sets e.g. `x-chaos: abort`
- everything else is untouched
- needs header propagation through the call chain, otherwise it only works
  one hop deep

Open questions:

- components that drop unknown headers break the chain silently
- the header must be stripped at the edge, so nobody can set it from outside
