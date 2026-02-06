# Fullstack Backend

Fastify backend that uses shared types from `@cortexair/fullstack-types`.

## Setup

```bash
pnpm install
pnpm dev
```

## Type Safety

Types are imported from the shared npm package:

```typescript
import type { User, ApiResponse } from '@cortexair/fullstack-types';
```

When types change:
1. Publish new version of `@cortexair/fullstack-types`
2. Update dependency in this repo
3. Fix any type errors

## Lambda Deployment

```bash
pnpm lambda:build
pnpm lambda:deploy
```
