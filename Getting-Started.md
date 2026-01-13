# Getting Started

## Install

```bash
npm install --save-dev jest-mq
```

## Enable matchers (recommended)

Add this once globally (preferred):

```ts
// jest.setup.ts
import "jest-mq/matchers";
```

Then ensure Jest loads it (example depends on your Jest config):

```ts
setupFilesAfterEnv: ["<rootDir>/jest.setup.ts"]
```