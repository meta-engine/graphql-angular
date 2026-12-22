# Changelog

All notable changes to `@metaengine/graphql-angular` will be documented in this file.

## [2.0.0]

Generated Angular services retain nullability at each list level and let the server apply omitted defaults.

**Migration** Check nullable rows and elements independently. Use `undefined` for a server default and `null` to clear a nullable variable.

[Generator 2.0.0](https://www.nuget.org/packages/MetaEngine.TypeScript.GraphQL.Angular/2.0.0)

## [1.1.1] - 2026-12-01

Maintenance release. Updated package publishing metadata. No changes to the CLI or generated output.

### Changes

- The npm README links the package guide and shows how to pin the MetaEngine CLI in a project.
- The package homepage points to the package guide on metaengine.eu.

## [1.1.0] - 2026-06-25

### Features

- **`--service-decorator [scope]`** — emit Angular 22's `@Service()` decorator instead of `@Injectable`. `@Service()` is shorthand for `@Injectable({ providedIn: 'root' })` (root-provided singleton); it auto-enables `inject()`-based DI and supersedes `--provided-in`. Pass `component-scoped` for `@Service({ autoProvided: false })`, registered manually in a component/route `providers` array. Generated code imports it as `NgService` to avoid name collisions. Requires Angular 22+.

  ```bash
  npx @metaengine/graphql-angular schema.graphql ./src/app/api --service-decorator
  ```

## [1.0.0] - 2026-06-09

Initial public release.

### Features

- **Angular 14+** — `@Injectable` services over `HttpClient` with RxJS observables
- **Queries, mutations & subscriptions** — typed operations generated directly from a GraphQL schema (SDL)
- **Native dependency injection** — configurable `providedIn` scope, base-URL injection token, and optional functional `inject()`
- **Tree-shakeable** — separate file per model and per operation type
- **Production-ready** — generated interceptor infrastructure, smart HTTP-status error handling, and exponential-backoff retries, available via CLI flags

### CLI Flags

#### GraphQL

- `--fragments` — emit reusable named fragments for object-type selections; operation query strings reference fragment spreads (`...UserFields`)

  ```bash
  npx @metaengine/graphql-angular schema.graphql ./src/app/api --fragments
  ```

- `--one-of-inputs` — render `@oneOf` input types as idiomatic TypeScript discriminated unions (exactly one member set)

  ```bash
  npx @metaengine/graphql-angular schema.graphql ./src/app/api --one-of-inputs
  ```

- `--custom-scalar <Scalar=target>` — override the TS type emitted for a custom scalar. Repeatable. Unsupported targets are hard errors — no silent fallbacks.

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

  Well-known scalars (`DateTime`, `Decimal`, `Long`, `UUID`, ...) are mapped to idiomatic TS types out of the box; any unmapped custom scalar defaults to `string`. Integer-like scalars map to `number` so values in request `variables` survive `JSON.stringify`.

#### Angular

- `--provided-in <scope>` — Angular injection scope (`root`, `any`, `platform`)
- `--base-url-token <name>` — injection token name for the base URL (default: `BASE_URL`)
- `--inject-function` — use `inject()` instead of constructor injection
- `--interceptors` — generate Angular interceptor infrastructure (`ApiMiddleware` functional `HttpInterceptorFn` pipeline) for cross-cutting concerns

  ```bash
  npx @metaengine/graphql-angular schema.graphql ./src/app/api --inject-function --provided-in root
  ```

#### Core

- `--options-threshold <n>` — parameter count threshold for options object (default: `4`)
- `--documentation` — render SDL type/field descriptions as JSDoc comments
- `--date-transformation` — convert Date-typed scalar fields (e.g. `DateTime`) in responses to `Date` objects
- `--types-barrel` — emit an `index.ts` barrel per folder plus a root `index.ts` re-exporting everything
- `--clean` — clean output directory (remove files no longer in generation)
- `--verbose` — verbose logging

#### Reliability

- `--error-handling` — smart error handling via RxJS `catchError`: `403` / `404` → null, `400` / `409` / `422` → error body, `401` / `500` / `502` / `503` → rethrow

  ```bash
  npx @metaengine/graphql-angular schema.graphql ./src/app/api --error-handling
  ```

- `--retries <max-attempts>` — RxJS `retry` interceptor reattempting retryable responses (429, 503) with exponential backoff

  ```bash
  npx @metaengine/graphql-angular schema.graphql ./src/app/api --retries 3
  ```
