# Framemere TypeScript SDKs

[![CI](https://github.com/Framemere/framemere-js/actions/workflows/ci.yml/badge.svg)](https://github.com/Framemere/framemere-js/actions/workflows/ci.yml)

Official TypeScript/JavaScript packages for **[Framemere](https://framemere.com/?utm_source=github&utm_medium=readme&utm_campaign=framemere-js)**, the pay-as-you-go API for image and video generation. Check `GET /v1/models` for the exact IDs available to your key before submitting a generation.

| Package | What it is |
| --- | --- |
| [`@tokport/client`](packages/client) | Zero-dependency client: sync calls, the queue (submit / status / stream / result / cancel), webhook verification and a server-side proxy for browser apps |
| [`@tokport/ai-sdk-provider`](packages/ai-sdk-provider) | Vercel AI SDK provider: `generateImage` and `experimental_generateVideo` |

The packages keep the `@tokport` scope and existing exports.

## Install

The packages are not on npm yet, so build them from this repository. You need Git and Node.js 22 or newer. In your project folder (an empty one works):

```bash
git clone https://github.com/Framemere/framemere-js.git
cd framemere-js
npm install
npm run build -w @tokport/client
npm pack -w @tokport/client --pack-destination ..
cd ..
npm install ./tokport-client-*.tgz
```

For the Vercel AI SDK provider, follow [its README](packages/ai-sdk-provider#install).

Save this as `example.mts`, set `FRAMEMERE_API_KEY` and run `npx tsx example.mts`:

```ts
import { TokPort } from "@tokport/client";

const client = new TokPort({ apiKey: process.env.FRAMEMERE_API_KEY! });
const image = await client.run("gpt-image-2", { prompt: "a neon koi", size: "1024x1024" });
console.log(image.data[0].url);
```

Get an API key at **[API keys](https://framemere.com/dashboard/keys?utm_source=github&utm_medium=readme&utm_campaign=framemere-js)**. Docs: [Client libraries](https://framemere.com/docs/clients?utm_source=github&utm_medium=readme&utm_campaign=framemere-js) · [Pricing](https://framemere.com/pricing?utm_source=github&utm_medium=readme&utm_campaign=framemere-js)

Other languages: [Python](https://github.com/Framemere/framemere-python) · [Go](https://github.com/Framemere/framemere-go)

## Development

```bash
bun install
bun test packages
bun run build
bun run generate   # refresh model ids from https://framemere.com/api/models
```

Release: bump the package's `version`, then push a tag such as `client-v0.1.1` or `ai-sdk-provider-v0.1.1`.

## License

MIT
