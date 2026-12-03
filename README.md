dispute-bus
===========

event-driven card disputes in go.
the api accepts a dispute, publishes a versioned event, and a processor
consumes it on its own schedule.

```
  client
    │  POST /v1/disputes
    ▼
  api (chi) ──▶ OpenDispute usecase ──▶ x.disputes (topic exchange)
    │ 202                                   │ dispute.opened.card.v1
                                            ▼
                               q.dispute.opened.card.v1
                                            │ qos 10, manual ack
                                            ▼
                                   processor-card-v1
```


layout
------

clean architecture: the usecase only knows an interface, never rabbitmq.

```
cmd/
  main.go                 http api on :8080
  processor/main.go       queue consumer
internal/
  usecases/               OpenDispute → DisputeOpenedV1 event
  interfaces/http/        routes + handlers
  interfaces/messaging/   Publisher interface
  infrastructure/rabbitmq connection, declare, publish
  application/            wiring
```


run
---

```sh
docker run -d -p 5672:5672 -p 15672:15672 rabbitmq:3-management

go run ./cmd               # api
go run ./cmd/processor     # consumer
```

```sh
curl -X POST localhost:8080/v1/disputes \
  -d '{"transaction_id":"tx_123","amount":49.90,"reason":"not_received"}'
# 202 Accepted
```


event
-----

```json
{
  "event_id": "...",
  "dispute_id": "...",
  "rail": "CARD",
  "transaction_id": "tx_123",
  "amount": 49.90,
  "reason": "not_received",
  "occurred_at": "2025-12-23T12:00:00Z"
}
```

routing keys follow `<aggregate>.<event>.<rail>.<version>`, so new rails
(pix, ach) and new versions get their own queues without touching old ones.


next
----

- [ ] real uuids for event + dispute ids
- [ ] outbox table so a publish can't be lost after a write
- [ ] dead-letter queue + retries
- [ ] pix rail
