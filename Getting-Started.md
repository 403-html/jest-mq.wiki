# Getting Started

`jest-mq` is testing utility designed to simplify the process of mocking and asserting message queue interactions within your Jest test environment. It provides intuitive mock implementations and assertion helpers, making it easier to test code that interacts with message queues.

## Key Features

* **Simple to Use:**  Just drop it into your Jest setup and you're good to go. No complicated configurations or anything.
* **Easy-Peasy API:** Sending and receiving messages is a breeze. The API just snapes to Jest's one – straight to the point.
* **Fancy Matchers:** We've got some custom Jest matchers that'll make assertions look better, and easy to read.
* **Async? No Problem:**  Testing async message handling is a piece of cake now.

## Installation

Install `jest-mq` as a development dependency using your preferred package manager:

```bash
npm install jest-mq --save-dev
// or
yarn add -D jest-mq
// or
pnpm add -D jest-mq
```

## Quick Start

Here's a basic, non-mocking service (_such are in other pages_) example to demonstrate how to use jest-mq:

```typescript
import { MessageQueue } from 'jest-mq'; // Import the MessageQueue class
import 'jest-mq/matchers'; // Import the custom matchers (optional)

describe('MessageQueue', () => {
  it('should send and receive a message', () => {
    const queue = new MessageQueue('test-queue');  // Create a new queue

    queue.sendMessage({ message: 'Hello, World!' });  // Send a message

    const message = queue.receiveMessage(); // Receive the message
    expect(message).toEqual({ message: 'Hello, World!', type: undefined, id: 0 }); // Assert on the message content

    expect(queue).toHaveEmptyQueue(); // Check if the queue is now empty.
  });
});
```

