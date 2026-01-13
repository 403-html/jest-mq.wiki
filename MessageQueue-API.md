# MessageQueue API

## `new MessageQueue<T>(name: string)`

Creates a deterministic in-memory queue instance, identified by `name`.

```ts
const queue = new MessageQueue<OrderCreated>("orders");
```

---

* `publish(message: T): Promise<void> | void | Promise<number> | number`

Publishes a message into the queue.

```ts
await queue.publish({ type: "order.created", orderId: "order-123" });
```

> Tip: keep your app code tolerant to sync/async publish so your prod broker client and test double can both fit.

---

* `subscribe(messageType: string | undefined, handler: (message: T) => Promise<void> | void): () => void`

Registers a consumer for a message type and returns an unsubscribe function.

```ts
const unsubscribe = queue.subscribe("order.created", async (msg) => {
  queue.ack(msg);
});
unsubscribe();
```

---

* `ack(message: T): void`

Acknowledges (confirms) a message after handling. In tests this lets you model the “handled” state.

---

* `receiveMessage(messageType?: string, remove = true): (T & { id: number }) | undefined`

Receives the next message (optionally filtered by type).

If `remove` is `false`, it *peeks* (doesn’t remove the mesage from the queue).

> Tip: Returned messages include deterministic `id`.

```ts
const peek = queue.receiveMessage("order.created", false);
const first = queue.receiveMessage("order.created");
```

---

* `flush(): Promise<void>`

Flushes queued messages through registered subscribers/handlers, so tests can assert side effects after consumption.

```ts
await queue.flush();
```