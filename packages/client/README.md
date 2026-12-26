# Framemere TypeScript client

TypeScript client for the [Framemere](https://framemere.com?utm_source=npm&utm_medium=readme&utm_campaign=framemere-js) image and video generation API. Zero dependencies; works in Node 18+, Bun, Deno and browsers (through the proxy).

The package is not on npm yet, so build it from [its repository](https://github.com/Framemere/framemere-js). You need Git and Node.js 22 or newer. In your project folder (an empty one works):

```bash
git clone https://github.com/Framemere/framemere-js.git
cd framemere-js
npm install
npm run build -w @tokport/client
npm pack -w @tokport/client --pack-destination ..
cd ..
npm install ./tokport-client-*.tgz
```

Get an API key at [API keys](https://framemere.com/dashboard/keys?utm_source=npm&utm_medium=readme&utm_campaign=framemere-js). Model ids and prices: [Model catalog](https://framemere.com/models?utm_source=npm&utm_medium=readme&utm_campaign=framemere-js).

```ts
import { TokPort } from "@tokport/client";

const client = new TokPort({ apiKey: process.env.FRAMEMERE_API_KEY! });

// Synchronous (images answer inline; videos submit + poll for you)
const image = await client.run("gpt-image-2", { prompt: "a neon koi", size: "1024x1024" });
console.log(image.data[0].url);

// Queue: submit, follow progress, get the result
const result = await client.subscribe("seedance-2-0-fast", { prompt: "waves at night", seconds: "5" }, {
  onQueueUpdate: (s) => console.log(s.status, s.queue_position),
});
console.log(result.video.url);

// Or step by step
const { request_id } = await client.queue.submit("seedream-5-pro", { prompt: "poster" }, { webhookUrl: "https://example.com/hook" });
for await (const s of client.queue.stream("seedream-5-pro", request_id)) console.log(s.status);
const out = await client.queue.result("seedream-5-pro", request_id);
```

Browser apps keep the key on the server with the proxy:

```ts
// app/api/framemere/route.ts (Next.js)
import { createRouteHandler } from "@tokport/client/proxy";
export const { GET, POST, PUT } = createRouteHandler({ apiKey: process.env.FRAMEMERE_API_KEY! });

// browser
const client = new TokPort({ proxyUrl: "/api/framemere" });
```

Verify webhooks with `verifyWebhook(rawBody, headers, secret)`.

Full guide: [Client libraries](https://framemere.com/docs/clients?utm_source=npm&utm_medium=readme&utm_campaign=framemere-js).

## Other languages

[Python](https://github.com/Framemere/framemere-python) · [Go](https://github.com/Framemere/framemere-go) · [All SDKs](https://github.com/Framemere)

## License

MIT
