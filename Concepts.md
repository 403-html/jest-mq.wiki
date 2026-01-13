# Concepts

## Why a tiny broker interface?

Instead of importing a specific MQ client everywhere, define a small interface your app needs:

* `publish(message)`
* `subscribe(messageType, handler) -> unsubscribe()`
* `ack(message)`

Then:
* prod/staging/dev envs wiring uses the real MQ client
* tests wiring uses `MessageQueue`

## Determinism

`MessageQueue` is deterministic by design. It assigns test-only metadata like:

* `id` (deterministic ordering)
* normalized message `type` used for routing

Your domain message types remain app-defined and clean.

> It's not a full broker emulator

This library is a test double + matchers. It doesn't try to emulate every broker feature.

> If you need retries, DLQs, delivery guarantees, etc. I hope to be added in the future