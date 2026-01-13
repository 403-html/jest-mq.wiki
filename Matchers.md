# Matchers

* `toBeInQueue(expectedMessage)`

Asserts that the given message exists in the queue.

```ts
expect(queue).toBeInQueue({ type: "order.created", orderId: "order-123" });
```

Notes:

* This is intended to read like native Jest matchers (expect(value).toX()).
* Messages may have test-only metadata (id), but you typically assert on your domain fields.

---

* `toHaveEmptyQueue()`

Asserts that the queue is empty.

```ts
expect(queue).toHaveEmptyQueue();
```

Typical use cases:

* After consuming all messages
* After calling flush()
* As a safety assertion to ensure no unexpected side effects

```ts
await queue.flush();
expect(queue).toHaveEmptyQueue();
```

> **Why this matcher exists?**  
> Checking for emptiness via `receiveMessage()`, internal state, or not checking it at all would:
>
> * Leak implementation details  
> * Make tests harder to read  
> * Allow tests to pass while silently publishing extra messages  
> * Let regressions in side effects go unnoticed  
> * Cause message contracts to drift without failing tests