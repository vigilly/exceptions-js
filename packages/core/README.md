# @vigilly/core

Shared internals of the [Vigilly](https://vigilly.dev) JavaScript clients: DSN parsing, OTLP URL building and the mapping from Vigilly options to Sentry SDK options.

**You usually want [`@vigilly/browser`](https://www.npmjs.com/package/@vigilly/browser) or [`@vigilly/node`](https://www.npmjs.com/package/@vigilly/node) instead.** They depend on this package, so you do not need to install it yourself. Install it directly only if you are building your own client on top of Vigilly's ingest.

```bash
npm install @vigilly/browser   # frontend apps
npm install @vigilly/node      # Node.js servers
```

## What it exports

- `parseVigillyDsn(dsn)`: parse a Vigilly DSN (`https://<publicKey>@<host>/api/observe/<projectId>`) into its parts. Throws `InvalidVigillyDsnError` on a malformed DSN.
- `envelopeTunnelUrl(components)`: the exceptions ingest URL, `https://<host>/api/observe/<projectId>/envelope/`.
- `toSentryDsn(components)`: a Sentry-valid DSN (numeric placeholder project id) for `Sentry.init`.
- `otlpBaseUrl`, `otlpSignalUrl`: OTLP endpoint URLs for `traces`, `metrics` and `logs`, derived from the DSN (`pathStyle: "standard"` gives the `/v1/{signal}` spec paths).
- `resolveVigillyOptions(options)`: turn `VigillyOptions` into the options passed to the Sentry SDK.
- Types: `VigillyOptions`, `ResolvedVigillyOptions`, `VigillyBreadcrumb`, `VigillyEvent`, `VigillyEventHint`, `VigillyDsnComponents`, `OtlpSignal`, `OtlpPathStyle`.

```ts
import { parseVigillyDsn, envelopeTunnelUrl } from "@vigilly/core";

const dsn = parseVigillyDsn("https://<publicKey>@vigilly.dev/api/observe/<projectId>");
envelopeTunnelUrl(dsn); // https://vigilly.dev/api/observe/<projectId>/envelope/
```

## Links

- Vigilly: https://vigilly.dev
- Source and issues: https://github.com/vigilly/exceptions-js

## License

MIT. These packages wrap the MIT-licensed Sentry JavaScript SDKs; see the [NOTICE](https://github.com/vigilly/exceptions-js/blob/main/NOTICE). Vigilly is not affiliated with or endorsed by Sentry.
