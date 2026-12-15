# @vigilly/browser

The [Vigilly](https://vigilly.dev) client for browsers: exceptions (a Sentry-compatible wrapper around `@sentry/browser`) plus OpenTelemetry tracing, in one call.

Page loads, `fetch` and XHR calls become spans exported over OTLP. Same-origin requests carry a W3C `traceparent` header, so your backend traces join the same trace.

## Install

```bash
npm install @vigilly/browser
```

The matching `@sentry/browser` SDK and the OpenTelemetry packages are installed as dependencies.

## Quick start

Copy your DSN from the Observe setup panel in Vigilly, then initialise once, as early as possible in your app:

```ts
import { Vigilly } from "@vigilly/browser";

Vigilly.initObserve({
  dsn: "https://<publicKey>@vigilly.dev/api/observe/<projectId>",
  service: "my-app",
  environment: "production",
});
```

No API key is needed in the browser: tracing is authorised by the public DSN.

## `initObserve` options

| Option | Default | What it does |
| --- | --- | --- |
| `dsn` | required | Your Vigilly DSN. |
| `service` | required | The component the data is filed under in Vigilly (OTLP `service.name` and the `service.name` tag on exceptions). |
| `environment` | none | For example `production` or `staging`. |
| `release` | none | Your app version, for example `my-app@1.2.3`. |
| `exceptions` | `true` | Capture uncaught errors and unhandled rejections. `false` turns exception reporting off. |
| `exceptionOptions` | none | Any other exception option: `sampleRate`, `ignoreErrors`, `beforeSend`, `beforeBreadcrumb`, `maxBreadcrumbs`, `attachStacktrace`, `normalizeDepth`, `debug`, `enabled`, `initialScope`. |
| `tracing` | `true` | `false` disables tracing. An object accepts `url`, `pathStyle`, `headers`, `propagateTo` and `instrument`. |

Tracing options:

- `url` and `pathStyle: "standard"` send traces to a plain OpenTelemetry collector (`/v1/traces`) instead of Vigilly ingest.
- `propagateTo: [/https:\/\/([a-z0-9-]+\.)?example\.com/]` also sends `traceparent` to those cross-origin APIs (the server must allow the header via CORS). Same-origin propagation is automatic.
- `headers` adds headers to the OTLP export request.
- `instrument` switches individual instrumentations on or off.

## Capturing errors yourself

```ts
import { Vigilly } from "@vigilly/browser";

try {
  doRiskyThing();
} catch (err) {
  Vigilly.captureException(err);
}

Vigilly.captureMessage("Something noteworthy happened", "warning");
Vigilly.addBreadcrumb({ category: "auth", message: "User logged in", level: "info" });
Vigilly.setUser({ id: "user_123" });
Vigilly.setTag("feature", "checkout");
Vigilly.setContext("order", { id: "ord_42", total: 99 });
```

Also available: `setTags`, `setExtra`, `setExtras`, `withScope`, `getCurrentScope`, `flush`, `close` and `getTracer`. Every function is also a named export (`import { captureException } from "@vigilly/browser"`).

If you only want exceptions, call `Vigilly.init({ dsn, release, environment })` instead of `initObserve`.

## React

Uncaught render errors are caught by React and never reach `window.onerror`, so report them from an error boundary:

```tsx
import React from "react";
import { Vigilly } from "@vigilly/browser";

export class ErrorBoundary extends React.Component<
  { fallback: React.ReactNode; children: React.ReactNode },
  { failed: boolean }
> {
  state = { failed: false };

  static getDerivedStateFromError() {
    return { failed: true };
  }

  componentDidCatch(error: Error, info: React.ErrorInfo) {
    Vigilly.withScope((scope) => {
      scope.setContext("react", { componentStack: info.componentStack });
      Vigilly.captureException(error);
    });
  }

  render() {
    return this.state.failed ? this.props.fallback : this.props.children;
  }
}
```

Call `Vigilly.initObserve` once before rendering (for example at the top of your entry file). In Next.js, do this in a client component or `instrumentation-client.ts`; use [`@vigilly/node`](https://www.npmjs.com/package/@vigilly/node) for the server side.

## Without a build step

Sites that cannot bundle an npm package can load the hosted script. It calls the same `initObserve` from its `data-*` attributes:

```html
<script async src="https://cdn.vigilly.dev/scripts/observe.js"
  data-dsn="https://<publicKey>@vigilly.dev/api/observe/<projectId>"
  data-service="my-app"
  data-env="production"></script>
```

The Observe setup panel in Vigilly shows the exact tag for your service.

## Not supported

Sentry profiling, session replay and custom Sentry integrations are not exposed. Sentry's own performance tracing is disabled so exceptions and OpenTelemetry never double-report.

## Links

- Vigilly: https://vigilly.dev
- Source and issues: https://github.com/vigilly/exceptions-js
- Server side: [`@vigilly/node`](https://www.npmjs.com/package/@vigilly/node)

## License

MIT. This package wraps the MIT-licensed Sentry JavaScript SDK; see the [NOTICE](https://github.com/vigilly/exceptions-js/blob/main/NOTICE). Vigilly is not affiliated with or endorsed by Sentry.
