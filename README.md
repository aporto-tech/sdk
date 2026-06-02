# Aporto SDK

Official SDK and CLI for building with Aporto.

Aporto gives developers one API key for paid AI skills, model routing, generated media,
search, audio, and agent payments.

## Install

```bash
npm install @aporto-tech/sdk
```

## Quick Start

```ts
import { AportoClient } from "@aporto-tech/sdk";

const aporto = new AportoClient({
  apiKey: process.env.APORTO_API_KEY!,
});

const run = await aporto.routing.runSkill({
  intent: "generate image",
  params: { prompt: "a cat on the moon" },
  waitForResult: true,
});

console.log(run.artifacts?.[0]?.url);
```

## Public Surface

- TypeScript SDK
- CLI examples
- API types
- Integration guides

Core routing, billing, provider selection, and abuse prevention live in the private
Aporto application repository.
