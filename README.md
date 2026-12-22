# MetaEngine GraphQL Angular

<!-- metaengine:distribution -->
[Package guide](https://www.metaengine.eu/packages/graphql-angular) · [npm](https://www.npmjs.com/package/@metaengine/graphql-angular) · [NuGet engine](https://www.nuget.org/packages/MetaEngine.TypeScript.GraphQL.Angular)

## Pinned MetaEngine CLI

For `graphql/angular` on linux-arm64, linux-x64, osx-arm64, osx-x64, win-x64, install the MetaEngine CLI into your project. Commit the npm lockfile with the generator configuration.

```sh
npm install --save-dev --save-exact @metaengine/cli@0.1.1
```

Use the repository-local `./node_modules/.bin/metaengine` command.
<!-- /metaengine:distribution -->

[![npm version](https://img.shields.io/npm/v/@metaengine/graphql-angular.svg)](https://www.npmjs.com/package/@metaengine/graphql-angular)
[![npm downloads](https://img.shields.io/npm/dm/@metaengine/graphql-angular.svg)](https://www.npmjs.com/package/@metaengine/graphql-angular)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

**Generate Angular TypeScript services and models from GraphQL schemas.**

Typed queries, mutations & subscriptions with native Angular dependency injection, HTTP interceptors, and smart error handling — generated straight from your schema (SDL).

---

## Quick Links

- **NPM Package**: [@metaengine/graphql-angular](https://www.npmjs.com/package/@metaengine/graphql-angular)
- **NuGet Package**: [MetaEngine.TypeScript.GraphQL.Angular](https://www.nuget.org/packages/MetaEngine.TypeScript.GraphQL.Angular)
- **Website**: [metaengine.eu/packages/graphql-angular](https://www.metaengine.eu/packages/graphql-angular)

---

## Features

- ✅ **Angular 14+** — `@Injectable` services over `HttpClient` with RxJS observables
- ✅ **Queries, mutations & subscriptions** — typed operations generated straight from SDL
- ✅ **Dependency Injection** — configurable `providedIn` scope + base-URL injection token
- ✅ **Modern inject()** — opt into functional injection (Angular 14+)
- ✅ **HTTP interceptors** — generated interceptor infrastructure for cross-cutting concerns
- ✅ **Smart error handling & retries** — HTTP-status routing (RxJS) and exponential-backoff retries
- ✅ **Reusable fragments** — opt into named fragment spreads with `--fragments`
- ✅ **`@oneOf` inputs** — idiomatic tagged-union input types with `--one-of-inputs`
- ✅ **Custom scalar mapping** — well-known scalars resolve to idiomatic TS types; override any with `--custom-scalar`
- ✅ **TypeScript** — fully typed clients and models
- ✅ **Tree-shakeable** — separate file per model and per operation type

---

## Upgrading to 2.0.0

Check nullable rows and elements independently. Use `undefined` for a server default and `null` to clear a nullable variable.

[Release notes](CHANGELOG.md)

## Installation

```bash
npm install --save-dev @metaengine/graphql-angular
```

Or use directly with npx:

```bash
npx @metaengine/graphql-angular <input> <output>
```

---

## Requirements

- Node.js 18.0 or later
- .NET 8.0 or later runtime ([Download](https://dotnet.microsoft.com/download))
- Angular 14.0 or later (for the generated code)

---

## Quick Start

### Recommended setup

```bash
npx @metaengine/graphql-angular schema.graphql ./src/app/api \
  --inject-function \
  --error-handling \
  --documentation
```

### Production setup

```bash
npx @metaengine/graphql-angular schema.graphql ./src/app/api \
  --provided-in root \
  --retries 3 \
  --error-handling
```

### With npm scripts

Add to your `package.json`:

```json
{
  "scripts": {
    "generate:api": "metaengine-graphql-angular schema.graphql ./src/app/api --inject-function --error-handling"
  }
}
```

Then run:
```bash
npm run generate:api
```

### More examples

```bash
# Custom DI scope + functional injection + custom base-URL token
npx @metaengine/graphql-angular schema.graphql ./src/app/api \
  --provided-in root \
  --inject-function \
  --base-url-token MY_API_URL

# Reusable fragments + tagged-union @oneOf inputs
npx @metaengine/graphql-angular schema.graphql ./src/app/api \
  --fragments \
  --one-of-inputs

# Map custom scalars to idiomatic TS types
npx @metaengine/graphql-angular schema.graphql ./src/app/api \
  --custom-scalar DateTime=string \
  --custom-scalar UUID=string
```

---

## CLI Options

| Option | Description | Default |
|--------|-------------|---------|
| `--fragments` | Emit reusable named fragments for object-type selections | `false` |
| `--one-of-inputs` | Generate idiomatic `@oneOf` input types (tagged-union inputs) | `false` |
| `--custom-scalar <Scalar=target>` | Map a GraphQL custom scalar to a TS type. Repeatable. See [Custom scalar mappings](#custom-scalar-mappings) | - |
| `--provided-in <scope>` | Angular injection scope (`root`, `any`, `platform`) | - |
| `--base-url-token <name>` | Injection token name for base URL | `BASE_URL` |
| `--inject-function` | Use `inject()` instead of constructor injection | `false` |
| `--interceptors` | Generate Angular interceptors for cross-cutting concerns | `false` |
| `--error-handling` | Smart error handling based on HTTP status semantics | `false` |
| `--retries <max-attempts>` | Enable retries with exponential backoff (status codes 429, 503) | - |
| `--documentation` | Generate JSDoc comments from SDL descriptions | `false` |
| `--date-transformation` | Convert Date-typed scalar fields (e.g. `DateTime`) in responses to `Date` objects | `false` |
| `--options-threshold <n>` | Parameter count for options object | `4` |
| `--types-barrel` | Emit an `index.ts` barrel per folder plus a root `index.ts` | `false` |
| `--clean` | Clean output directory (remove files not in generation) | `false` |
| `--verbose` | Enable verbose logging | `false` |
| `--help, -h` | Show help message | - |

---

## Generated Code Structure

```
output/
  ├── models/                       # One file per type (object, input, enum, union)
  │   ├── user.ts                   # export interface User { ... }
  │   ├── role.ts                   # export type Role = 'ADMIN' | 'MEMBER' | ...
  │   ├── scalars.ts                # custom scalar type aliases
  │   └── ...
  ├── services/
  │   ├── query.service.ts          # @Injectable query service
  │   ├── mutation.service.ts       # @Injectable mutation service
  │   ├── subscription.service.ts   # @Injectable subscription service
  │   ├── base-api.service.ts       # shared base service (HttpClient, request helpers)
  │   ├── graphql-response.ts       # GraphQL response envelope type
  │   ├── query-queries.ts          # hoisted query-string constants
  │   ├── fragments.ts              # (with --fragments) reusable named fragments
  │   └── ...
  └── injection-token.ts            # base URL + GraphQL WebSocket injection tokens
```

- With `--retries`, `services/api-interceptors.ts` is emitted (a retry interceptor + `provideHttpClient(withInterceptors(...))` wiring).
- With `--interceptors` + `--error-handling`, error routing is delivered through `services/api-interceptors.ts` rather than inline in the base service.

---

## Angular features

### Dependency injection

```bash
npx @metaengine/graphql-angular schema.graphql ./src/app/api --provided-in root --base-url-token MY_API_URL
```

`--provided-in root` makes the generated services tree-shakeable singletons. `--base-url-token` names the injection token your services read for the base URL. `--inject-function` switches generated services from constructor injection to Angular's `inject()`.

### Interceptors

```bash
npx @metaengine/graphql-angular schema.graphql ./src/app/api --interceptors --error-handling
```

Generates `services/api-interceptors.ts` with an `ApiMiddleware` (functional `HttpInterceptorFn`) pipeline, routing cross-cutting concerns (error handling, retries) the idiomatic Angular way instead of inline in the base service.

### Smart error handling

```bash
npx @metaengine/graphql-angular schema.graphql ./src/app/api --error-handling
```

Pipes RxJS `catchError` through the base service with HTTP-status routing — `403` / `404` resolve to `null`, `400` / `409` / `422` return the error body, `401` / `500` / `502` / `503` rethrow.

### Retries

```bash
npx @metaengine/graphql-angular schema.graphql ./src/app/api --retries 3
```

Emits an RxJS `retry` interceptor that reattempts retryable responses (429, 503) up to the given number of attempts with exponential backoff.

### Reusable fragments

```bash
npx @metaengine/graphql-angular schema.graphql ./src/app/api --fragments
```

Emits `services/fragments.ts` with one named fragment per object type. Operation query strings reference fragment spreads (`...UserFields`) instead of repeating field sets.

### `@oneOf` inputs

```bash
npx @metaengine/graphql-angular schema.graphql ./src/app/api --one-of-inputs
```

Renders `@oneOf` input types as idiomatic TypeScript discriminated unions where exactly one member may be set. Without the flag, the input renders as a plain interface with all-optional fields.

### Subscriptions

Subscription operations are generated into `services/subscription.service.ts`. The WebSocket endpoint is supplied at runtime through the generated injection token.

---

## Custom scalar mappings

GraphQL custom scalars resolve to idiomatic TypeScript types. Well-known scalars are mapped out of the box; any other custom scalar defaults to `string`.

| GraphQL scalar | TypeScript type |
|----------------|-----------------|
| `DateTime`, `Date`, `Time`, `DateTimeOffset` | `Date` |
| `Decimal`, `Long`, `BigInt`, `ULong`, `UInt`, `Short`, `Byte` | `number` |
| `UUID`, `Guid`, `Email`, `URL`, `URI` | `string` |

Use `--custom-scalar` to override the TS type emitted for a scalar. Repeatable. Unsupported targets are hard errors — no silent fallbacks.

| Target | Emitted TS type |
|--------|-----------------|
| `string` | `string` |
| `number` | `number` |
| `boolean` | `boolean` |
| `Date` | `Date` |

```bash
npx @metaengine/graphql-angular schema.graphql ./src/app/api \
  --custom-scalar DateTime=string \
  --custom-scalar UUID=string
```

> Integer-like scalars (`Long`, `BigInt`, `ULong`) map to `number` by design so values carried in request `variables` survive `JSON.stringify`. A `bigint` target is therefore not offered.

---

## See it live

Try the generator with your own schema at <https://www.metaengine.eu/converters>.

---

## Programmatic Usage

The NuGet package allows programmatic use in .NET projects. See the [website documentation](https://www.metaengine.eu/packages/graphql-angular) for full C# API reference.

---

## Support

- **Issues**: [GitHub Issues](https://github.com/meta-engine/graphql-angular/issues)
- **Email**: info@metaengine.eu
- **Website**: [metaengine.eu](https://www.metaengine.eu)

---

## License

MIT License - see [LICENSE](./LICENSE) file for details.

---

## About This Repository

This is the **documentation and issue tracking repository** for MetaEngine GraphQL Angular. The compiled NPM package is available at [@metaengine/graphql-angular](https://www.npmjs.com/package/@metaengine/graphql-angular).

Source code is proprietary, but the package is free to use under MIT license.
