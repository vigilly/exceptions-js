# @vigilly/node

The [Vigilly](https://vigilly.dev) client for Node.js: exceptions (a Sentry-compatible wrapper around `@sentry/node`) plus OpenTelemetry traces, metrics and logs, in one call.

## Install

```bash
npm install @vigilly/node
```

The matching `@sentry/node` SDK and the OpenTelemetry packages are installed as dependencies.

## Quick start

Copy your DSN and API key from the Observe setup panel in Vigilly. Initialise once at process start, before your server handles requests:

```ts
import { initObserve, observeRequestMiddleware } from "@vigilly/node";

initObserve({
  dsn: "https://<publicKey>@vigilly.dev/api/observe/<projectId>", // exceptions (public DSN)
  service: "my-app",
  environment: "production",
  otlp: { apiKey: process.env.VIGILLY_OBSERVE_API_KEY }, // metrics + logs export (Authorization: Bearer)
});

server.use(observeRequestMiddleware()); // request spans + http.server.* metrics
```

The API key is needed for server-side OTLP (metrics and logs). Create one in Vigilly under Settings.

## `initObserve` options

| Option | Default | What it does |
| --- | --- | --- |
| `dsn` | required | Your Vigilly DSN. |
| `service` | required | The component the data is filed under in Vigilly: OTLP `service.name` and the exception `server_name`. |
| `environment` | none | For example `production` or `staging`. |
| `release` | none | Your app version, for example `my-app@1.2.3`. |
| `exceptions` | `true` | Report uncaught exceptions. `false` turns exception reporting off. |
| `captureAbortErrors` | `false` | Aborted-request errors (`aborted`, `ECONNRESET`, premature close) are dropped by default; `true` reports them. |
| `exceptionOptions` | none | Any other exception option: `sampleRate`, `ignoreErrors`, `beforeSend`, `beforeBreadcrumb`, `maxBreadcrumbs`, `attachStacktrace`, `normalizeDepth`, `debug`, `enabled`, `initialScope`. |
| `traces` | `true` | OpenTelemetry traces. |
| `metrics` | `true` | OpenTelemetry metrics. |
| `logs` | `true` | OpenTelemetry logs. `{ console: false }` keeps the log provider but stops bridging `console.*`. |
| `otlp` | see below | `{ endpoint, pathStyle, apiKey, headers, metricIntervalMillis }`. |

By default OTLP goes to Vigilly ingest (`<host>/api/observe/<projectId>/{signal}/otlp`), with metrics exported every 60 seconds. To send to any OpenTelemetry Collector instead, set its origin and the spec paths:

```ts
initObserve({
  dsn,
  service: "my-app",
  otlp: { endpoint: "http://127.0.0.1:4318", pathStyle: "standard" },
});
```

## Express and other Connect-style servers

`observeRequestMiddleware()` works with Express, Connect, Polka and the like. It creates a server span per request (`<METHOD> <route>`) and records `http.server.request.duration` and `http.server.requests`. Id-like path segments (numbers, UUIDs, cuids) collapse to `:id` so cardinality stays low.

```ts
import express from "express";
import { initObserve, observeRequestMiddleware } from "@vigilly/node";

initObserve({ dsn, service: "my-api", environment: "production" });

const app = express();
app.use(observeRequestMiddleware());
```

Options: `ignore(path, req)` skips a request, `normalizeRoute(path)` replaces the route labelling, and `tracer` / `meter` override the defaults.

Mount it before your routes. Custom servers get no automatic request instrumentation, so this middleware is what produces request spans.

## Next.js

Next's built-in server does not take Connect middleware, so initialise from `instrumentation.ts`:

```ts
// instrumentation.ts
export async function register() {
  if (process.env.NEXT_RUNTIME === "nodejs") {
    const { initObserve } = await import("@vigilly/node");
    initObserve({
      dsn: process.env.VIGILLY_DSN!,
      service: "my-next-app",
      environment: process.env.NODE_ENV,
      otlp: { apiKey: process.env.VIGILLY_OBSERVE_API_KEY },
    });
  }
}
```

If you run Next behind a custom server (Express, Fastify), mount `observeRequestMiddleware()` on it as above. For the browser side use [`@vigilly/browser`](https://www.npmjs.com/package/@vigilly/browser).

## Your own errors, metrics and spans

```ts
import { Vigilly, getMeter } from "@vigilly/node";

Vigilly.captureException(new Error("boom"));
Vigilly.captureMessage("Something noteworthy happened", "warning");
Vigilly.setUser({ id: "user_123" });
Vigilly.setTag("feature", "checkout");

getMeter().createCounter("orders.placed").add(1, { plan: "pro" });
```

Use `getTracer()`, `getMeter()` and `getLogger()` rather than the OpenTelemetry global registry: `@sentry/node` registers its own global providers, so global lookups would send data to Sentry's pipeline instead of Vigilly. Also available: `addBreadcrumb`, `setContext`, `setTags`, `setExtra`, `setExtras`, `withScope`, `getCurrentScope`, `flush`, `close` and `shutdownObserve` (call it on shutdown to flush pending telemetry).

If you only want exceptions, call `Vigilly.init({ dsn, release, environment })` instead of `initObserve`.

## One `@opentelemetry/api` version

OpenTelemetry's global registry is version-checked, and two copies in your dependency tree break registration. Keep your app on a single deduped `@opentelemetry/api` (`^1.9.1`), for example with an `overrides` entry.

## Not supported

Sentry profiling, session replay, cron monitoring and custom Sentry integrations are not exposed. Sentry's own performance tracing is disabled so exceptions and OpenTelemetry never double-report.

## Links

- Vigilly: https://vigilly.dev
- Source and issues: https://github.com/vigilly/exceptions-js
- Browser side: [`@vigilly/browser`](https://www.npmjs.com/package/@vigilly/browser)

## License

MIT. This package wraps the MIT-licensed Sentry JavaScript SDK; see the [NOTICE](https://github.com/vigilly/exceptions-js/blob/main/NOTICE). Vigilly is not affiliated with or endorsed by Sentry.
