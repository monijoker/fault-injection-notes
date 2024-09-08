# HTTP vs TCP fault injection

Rough notes. Starting point: Toxiproxy works well for TCP level faults, but a
lot of the failures I actually care about are HTTP level.

## TCP level (Toxiproxy)

Toxiproxy is a TCP proxy between the app and a dependency. Faults ("toxics")
are added per proxy:

- `latency` - delay (+ jitter) on the data
- `bandwidth` - throughput limit
- `timeout` - stops data, closes the connection after the timeout (never closes with 0)
- `reset_peer` - closes with RST
- `slow_close`, `slicer`, `limit_data`
- disabling the proxy = connection refused

Every toxic has a direction (`upstream` / `downstream`) and a `toxicity`,
the probability that it applies to a connection.

### Examples

    # proxy in front of redis
    toxiproxy-cli create -l localhost:26379 -u localhost:6379 redis

    # 1s latency on responses
    toxiproxy-cli toxic add -t latency -a latency=1000 redis

    # same through the HTTP API, named, only half of the connections
    curl -s -X POST localhost:8474/proxies/redis/toxics -d '{
      "name": "slow", "type": "latency", "stream": "downstream",
      "toxicity": 0.5, "attributes": {"latency": 1000, "jitter": 200}
    }'

    # remove it again
    toxiproxy-cli toxic remove -n slow redis

    # remove all toxics, re-enable all proxies
    curl -s -X POST localhost:8474/reset

## Limitations

- Doesn't understand HTTP. No way to return a 503, or a 429 with
  `Retry-After`. Closest thing is dropping the connection.
- Can't target one endpoint. If `/payments` and `/health` go to the same
  upstream through the same proxy, both get the fault.
- Can't match on headers, so no "only for test traffic" faults.
- Toxicity is per connection, not per request. With keep-alive and connection
  pools one unlucky connection carries many requests, so the effective error
  rate is not the number you set.
- TLS is opaque to it. Fine for TCP faults, rules out anything based on content.
- The app has to be pointed at the proxy address. Config change per
  dependency, awkward in Kubernetes.

## HTTP level

Faults applied by something that parses HTTP: a sidecar proxy, the mesh,
a middleware inside the app.

- can return a status code, delay or abort a % of *requests*
- can match on path, method, headers
- needs to see plain HTTP (terminate TLS or sit inside the mesh)

## Comparison

| | TCP (Toxiproxy) | HTTP level |
|---|---|---|
| Latency | yes | yes |
| Connection reset / refused | yes | abort, depends on tool |
| Status codes (503, 429) | no | yes |
| Per endpoint | no | yes |
| Header matching | no | yes |
| Probability | per connection | per request |
| Non-HTTP (DB, Redis, Kafka) | yes | no |
| Scoping | per proxy | path / method / header |
| Built-in expiry | no | depends on tool |
| Setup | point the app at the proxy | sidecar / mesh / middleware |

See also [scoped rules](scoped-rules.md) and [rule expiry](rule-expiry.md).
