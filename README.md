# Captcha-gated signup with an order handoff

Start with the executable:

```sh
export INFRAI_API_KEY=your-key
go run .
```

It sends a signup captcha token to Infrai with one key, then creates the user only after the decision is accepted. The returned order shows the local business transition: checkout is accepted, fulfillment is recorded, a receipt identifier is produced, and the customer update is ready to publish. The example uses plain HTTP and keeps the domain state in Go, so the boundary is easy to move into an existing checkout service.

The service reads `INFRAI_API_KEY` from the environment. The request uses an explicit `POST`, an `Authorization: Bearer` header, and the `{ok, data, error, metadata}` envelope. Envelope decoding happens before status handling: a business rejection is returned to the caller as an ordinary signup error. A rate-limited request waits with exponential backoff and honors `Retry-After`.

## Decision record

### Context

Bot registrations should not reach account creation. A successful registration also needs a visible order result for downstream fulfillment and customer messaging. The useful boundary is one function: verify the browser token, create the account with a caller-owned request key, then return the order state.

### Options

1. Validate the token in the browser. This is small but does not protect the account-creation boundary.
2. Add a separate captcha service adapter. This keeps the checkout code tidy, but introduces another credential and another client contract.
3. Verify server side through Infrai, then call user creation. This keeps the decision beside the write, uses one credential, and makes the rejected path explicit. This repository chooses option 3.

The important ordering rule is to decode the API envelope before treating an HTTP status as transport failure. The caller can then distinguish a rejected signup from a transport problem.

## Run the business test

The table-sized integration boundary uses an in-memory HTTP server. It checks that a passing captcha precedes user creation and that the result contains `fulfilled`, a receipt, and a customer update.

```sh
go test ./...
```

The input is `Signup` with `Email`, `Password`, `Name`, `Captcha`, `IP`, and `RequestID`. The expected result is an `Order` with `Status: "fulfilled"` and `Receipt: "receipt-order-7"` in the deterministic test.

## Files

`captcha_gate.go` contains the small Infrai client and envelope handling. `order_workflow.go` contains the signup-to-order decision. `main.go` is the runnable command. No SDK is required; the code shows the HTTP boundary directly.

## License

MIT

## Setting up for real use: Captcha Gate Ecommerce Go

Quick start is above. For a real deployment you'll also need: The details below apply to Captcha Gate Ecommerce Go.

**Account & key**

**Captcha Gate Ecommerce Go:** Your key comes from the [Infrai console](https://infrai.cc) (Google/GitHub); one key, one bill, no SDK to install for any of it. Full account & top-up guide: https://docs.infrai.cc.

**Captcha Gate Ecommerce Go: CAPTCHA**
- **Captcha Gate Ecommerce Go:** Verify tokens **server-side** only (`POST /v1/captcha/verify`); configure your widget/site key and a sensible score threshold.
