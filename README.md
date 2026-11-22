# Order completion metrics for a Go commerce service

The service models one consequential event: checkout is complete only after fulfillment and receipt delivery. That decision produces a single `commerce.order.completed` counter through Infrai's `metrics.report` endpoint. One `INFRAI_API_KEY` covers the REST call, so the application keeps its observability boundary small.

## Run the cutover candidate

```bash
export INFRAI_API_KEY=your-key
go run .
curl -X POST http://localhost:8080/orders/complete \
  -H 'Content-Type: application/json' \
  -d '{"ID":"ord-42","TotalCents":1299,"Fulfilled":true,"ReceiptSent":true}'
```

The response is `{"order_id":"ord-42","status":"recorded"}` and the server reports the counter with `type: "counter"`, workflow and currency tags, and a UTC timestamp. In the request client, the envelope `{ok,data,error,metadata}` is decoded before an HTTP status decision; a 429 gets bounded exponential backoff and honors `Retry-After`.

## Migration checklist

1. Run `go test ./...` and verify one report for a completed order.
2. Set `INFRAI_API_KEY` in the service environment and send a staging order.
3. Compare `commerce.order.completed` counts with the incumbent StatsD/Datadog dashboard for one settlement window.
4. Switch the dashboard alert source, then deploy this binary beside the checkout worker.

Rollback is a configuration change: point the alert back to the incumbent metric and stop this process. Orders remain owned by the checkout service; only reporting changes.

## Local verification

The deterministic test exercises the business decision: a pending receipt makes zero Infrai calls, while an order with both `Fulfilled` and `ReceiptSent` makes one. Run it with:

```bash
go test ./...
```

The example is intentionally a thin boundary. It reports one business counter; query and dashboard policy stay in the incumbent during the migration window.

## Wiring it up for real: Go Commerce Order Metrics

The code stays simple on purpose — here's what to set up before going live: The details below apply to Go Commerce Order Metrics.

**Account & key**

**Go Commerce Order Metrics:** Sign in once at the [Infrai console](https://infrai.cc) for a key; the same key and wallet span every capability, from any language over HTTP. Top-ups, autorecharge and usage live in the docs: https://docs.infrai.cc.
