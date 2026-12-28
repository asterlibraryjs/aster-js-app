# `@aster-js/app` — AI Agent Reference

> Stand-alone, exhaustive technical reference for AI coding agents consuming, extending, or maintaining `@aster-js/app` (v2.3.0).

## 1. Overview & Mental Model

`@aster-js/app` is a modular, IoC-driven SPA framework built on `@aster-js/ioc`, `@aster-js/core`, `@aster-js/async`, `@aster-js/collections`, `@aster-js/decorators`, `@aster-js/dom`, `@aster-js/events`, and `@aster-js/iterators`.

Core architectural invariants:
- **Route-Driven `ApplicationPart` Tree**: The root `SinglePageApplication` and every child `ApplicationPart` each own a child `IIoCModule` scope (`@aster-js/ioc`). Navigating down a URL hierarchy activates a single active chain (`root -> activeChild -> activeChild -> ...`).
- **Lazy Load + Cached Reuse**: `IApplicationPart.load(name, route, handler)` instantiates and starts a child part the **first** time `name` is loaded, stores it in `_children`, and activates it. Subsequent navigations to the same child `name` reuse the existing `ApplicationPart` instance: if it was deactivated earlier (or activated with a different `Route`), `activated` runs again (not `setup`); if it is **already active with the exact same `Route`**, `activate()` increments `childVersion` and returns without re-running `activated`.
- **Container-Scoped Routing & Route Data**: Each `ApplicationPart` gets its own `ServiceScope.container` instances of `IApplicationPart`, `IRouter`, `IRoutingTable`, `IRoutingHandlerInvoker`, `IContainerRouteData`, `IPartRouteData`, and `INavigationService`.
- **Two Route Data Scopes**: `IPartRouteData` exposes the **parent's** `IContainerRouteData` (the route that loaded this part); `IContainerRouteData` exposes the route matched **inside** this part's own routing table (merged with `IAmbientValues`).
- **Implicit & Explicit Lifecycle Management**: Services can implement `IApplicationPartLifecycle` explicitly (`@ServiceContract(IApplicationPartLifecycle)`) or define hook symbols/decorators (`@ApplicationPartSetup`, `@ApplicationPartActivated`, `@ApplicationPartDeactivated`) on any singleton/scoped service (auto-wrapped in `ApplicationPartLifecycleWrapper`, which also tracks returned `IDisposable`s).
- **View-Layer Agnostic Controllers**: Controllers bind routes with `@Controller` + `@RoutePath` and return `IRoutingResult` objects executed against the current `IApplicationPart`.

---

## 2. Bootstrap, Configuration & IoC Services

### `SinglePageApplication` Static Entry Points
```ts
export class SinglePageApplication extends ApplicationPart {
    get parent(): IIoCModule;
    navigate(url: string, replace?: boolean): Promise<void>;
    start(): Promise<boolean>;

    static create(
        appName: string,
        ...handlerCtors: Constructor<IAppConfigureHandler>[]
    ): IApplicationPartBuilder;

    static start(
        appName: string,
        configHandler: Constructor<IAppConfigureHandler> | AppConfigureDelegate
    ): Promise<SinglePageApplication>;
}
```
- `SinglePageApplication.create(appName, ...handlerCtors)`:
  1. Creates a root `IoCKernel` configured with `x.addConsoleLogger(LogLevel.trace)` (which also provides `ILogger` and `IClock`).
  2. Creates a `SinglePageAppBuilder` child scope named `appName`.
  3. Instantiates each `handlerCtor` via `kernel.services.createInstance(handlerCtor)` and invokes `handler[configure](builder)`.
  4. Accepts only `Constructor<IAppConfigureHandler>[]` (wrap delegates with `IAppConfigureHandler.create(...)`).
  5. **Does NOT automatically include `DefaultApplicationConfigureHandler`** — pass it explicitly if you want `IAmbientValues`, `RoutingOptions`, and browser navigation handlers.
  6. Note that `builder.build()` has TypeScript return type `IIoCModule` (inherited from `IIoCContainerBuilder`); narrow via `asserts.instanceOf(app, SinglePageApplication)` when calling `app.navigate()` or accessing `IApplicationPart` properties.
- `SinglePageApplication.start(appName, configHandler)`:
  - Resolves `configHandler` via `IAppConfigureHandler.resolve(...)`, calls `SinglePageApplication.create(appName, DefaultApplicationConfigureHandler, handler).build()`, calls `await app.start()`, asserts `SinglePageApplication`, and returns the running instance.
- `app.start()`:
  - Starts the parent `IoCKernel`, then starts the root `IIoCModule` (which invokes `ApplicationPartLifecycleHooks.setup`); only if both return `true`, calls `this.activatePart(this)` (which invokes `ApplicationPartLifecycleHooks.activated` — triggering `DefaultNavigationHandler` to evaluate the initial browser URL) and returns `true`.

### `IAppConfigureHandler` & `IAppConfigureMiddleware`
```ts
export const configure = Symbol("configure");
export const beforeConfigure = Symbol("beforeConfigure"); // exported symbol (reserved / unused internally)
export const afterConfigure = Symbol("afterConfigure");   // exported symbol (reserved / unused internally)

export interface IAppConfigureHandler {
    [configure](builder: IApplicationPartBuilder, host?: IApplicationPart): void;
}

export type AppConfigureDelegate = (builder: IApplicationPartBuilder, host?: IApplicationPart) => void;

export namespace IAppConfigureHandler {
    export function create(callback: AppConfigureDelegate): Constructor<IAppConfigureHandler>;
    export function resolve(
        configHandler: Constructor<IAppConfigureHandler> | AppConfigureDelegate
    ): Constructor<IAppConfigureHandler>;
}

export class CallbackConfigureHandler implements IAppConfigureHandler {
    constructor(callback: AppConfigureDelegate);
    [configure](builder: IApplicationPartBuilder, host?: IApplicationPart): void;
}

export type NextAppConfigureMiddlewareCallback = (builder: IApplicationPartBuilder, host?: IApplicationPart) => void;

export interface IAppConfigureMiddleware {
    [configure](
        builder: IApplicationPartBuilder,
        host: IApplicationPart | undefined,
        next: NextAppConfigureMiddlewareCallback
    ): void;
}

export function UseConfigureMiddleware<T extends IAppConfigureMiddleware, TArgs extends any[] = any[]>(
    type: Constructor<T, TArgs>,
    ...args: TArgs
): <TCtor extends Constructor<IAppConfigureHandler>>(target: TCtor) => TCtor;
```
- `IAppConfigureHandler.resolve()` detects a handler class by checking `configHandler.prototype && configure in configHandler.prototype`; otherwise wraps the delegate in `CallbackConfigureHandler`.
- When loading a child part, `ApplicationPart.load()` instantiates the handler class via `this.services.createInstance(handlerCtor)`, so handler constructors **support full DI** (e.g., `@IContainerRouteData`) from the parent part.
- `@UseConfigureMiddleware(MiddlewareCtor, ...args)` wraps a handler class's `[configure]` method; the middleware runs around `next(builder, host)`.

### Default Service Registrations

All built-in tokens use `ServiceIdentifier({ name, namespace: "@aster-js/app", unique: true })`.

#### Registered on Every `ApplicationPart` (`createApplicationPartModule`)

| Service Token | Exported? | Lifetime | Scope | Default Implementation |
| :--- | :---: | :--- | :--- | :--- |
| `IApplicationPart` | Yes | Instance | `container` | The `ApplicationPart` instance itself |
| `IPartRouteData` | Yes | Scoped (`tryAdd`) | `container` | `PartRouteData` |
| `IContainerRouteData` | Yes | Scoped (`tryAdd`) | `container` | `ContainerRouteData` |
| `IRoutingObserver` | Yes | ScopedFactory (`tryAdd`) | `container` | `ContainerRouteDataRoutingObserverFactory` (returns `ContainerRouteData`) |
| `IAmbientRouteValuesObserver` | Yes | ScopedFactory (`tryAdd`) | `container` | `ContainerAmbientRouteValuesObserverFactory` (returns `ContainerRouteData`) |
| `INavigationService` | Yes | Scoped (`tryAdd`) | `container` | `DefaultNavigationService` (`baseArgs: [history]`) |
| `IUrlValueConverterFactory` | Yes | Singleton (`tryAdd`) | default (`both`) | `DefaultUrlValueConverterFactory` |
| `IUrlValueValidatorFactory` | No (internal) | Singleton (`tryAdd`) | default (`both`) | `DefaultUrlValueValidatorFactory` |
| `IRouteParser` | Yes | Singleton (`tryAdd`) | default (`both`) | `DefaultRouteParser` |
| `IRoutingTable` | Yes | Singleton (`tryAdd`) | `container` | `DefaultRoutingTable` |
| `IRouter` | Yes | Scoped (`tryAdd`) | `container` | `DefaultRouter` |
| `IRoutingHandlerInvoker` | Yes | Scoped (`tryAdd`) | `container` | `DefaultRoutingHandlerInvoker` |
| `IApplicationPartLifecycle` | Yes | Scoped (implicit wrappers) | `container` | `ApplicationPartLifecycleWrapper` per non-transient service with lifecycle hooks |

#### Registered on Root by `DefaultApplicationConfigureHandler`

| Service Token | Exported? | Lifetime | Scope | Default Implementation |
| :--- | :---: | :--- | :--- | :--- |
| `RoutingOptions` | No (internal) | Instance | default | `defaultRoutingOptions` (`{ linkTagSelectors: "a", assignLocationForUnhandled: true, partRouteValueName: "part" }`) |
| `IApplicationPartLifecycle` | Yes | Singleton | `container` | `DefaultNavigationHandler` (`baseArgs: [location]`) |
| `IApplicationPartLifecycle` | Yes | Singleton | `container` | `HistoryNavigationHandler` (`baseArgs: [location, window]`) |
| `IApplicationPartLifecycle` | Yes | Singleton | `container` | `HyperlinkNavigationHandler` |
| `IAmbientValues` | Yes | Singleton | `both` | `AmbientValues` |
| `IAmbientRouteValuesObserver` | Yes | Singleton | `container` | `HistoryAmbientRouteValuesObserver` (`baseArgs: [location, history]`) |

---

## 3. `IApplicationPart` & `IApplicationPartBuilder`

### `IApplicationPart`
```ts
export const IApplicationPart = AppServiceId<IApplicationPart>("IApplicationPart");

export interface IApplicationPart extends IIoCModule {
    readonly childVersion: number;
    readonly activeChild: IApplicationPart | undefined;
    readonly activeRoute: Route | undefined;

    getChild(name: string): IApplicationPart | undefined;
    load(
        name: string,
        route: Route,
        configHandler: Constructor<IAppConfigureHandler> | AppConfigureDelegate
    ): Promise<IApplicationPart>;
    activate(name: string, route: Route): Promise<void>;
    desactivate(name: string): Promise<void>; // Note exact spelling: "desactivate"
}
```
### `ApplicationPart` (Exported Abstract Base Class)
```ts
export abstract class ApplicationPart extends DisposableHost implements IApplicationPart {
    readonly name: string;
    readonly path: string;
    abstract readonly parent: IIoCModule;
    readonly running: boolean;
    readonly childVersion: number;
    readonly activeRoute: Route | undefined;
    readonly activeChild: IApplicationPart | undefined;
    readonly ready: PromiseLike<this>;
    readonly abortToken: AbortToken;
    readonly services: ServiceProvider;
    readonly logger: ILogger;

    constructor(builder: IIoCContainerBuilder);
    getChild(name: string): IApplicationPart | undefined;
    start(): Promise<boolean>;
    load(name: string, route: Route, configHandler: Constructor<IAppConfigureHandler> | AppConfigureDelegate): Promise<IApplicationPart>;
    activate(name: string, route: Route): Promise<void>;
    desactivate(name: string): Promise<void>;
    createChildScope(name: string): IIoCContainerBuilder; // throws if child name already exists
    [Symbol.asyncIterator](): AsyncIterator<IIoCModule, any, undefined>;
}
```
- `childVersion`: starts at `-1` when no child is active; increments on every `activate()` call (including no-op re-activation of the already-active child/route). `DefaultRouter` uses `childVersion` to detect whether a child router re-activated a grandchild; if unchanged, the grandchild is deactivated.
- `activate(name, route)`: throws `'"name" parameter cannot be null or empty'` if `!name`. If `activeRoute === route && activeChild?.name === name`, increments `childVersion` and returns early without calling `deactivated`/`activated`.
- **Disposal**: Disposing an `ApplicationPart` disposes all children and removes itself from its parent's `_children` map (clearing `_current` if it was active). Supports `using app = await SinglePageApplication.start(...)`.

### `IApplicationPartBuilder`, `ApplicationPartBuilder` & `SetupIoCContainerBuilder`
```ts
export interface IApplicationPartBuilder extends IIoCContainerBuilder {
    addAction<T>(path: string, serviceId: ServiceIdentifier, action: ServiceRouterAction<T>): IApplicationPartBuilder;
    addAction(path: string, action: RouterAction): IApplicationPartBuilder;
    addPart(path: string, configHandler: Constructor<IAppConfigureHandler> | AppConfigureDelegate): IApplicationPartBuilder;
    addController(ctor: Constructor): IApplicationPartBuilder;
}

export abstract class ApplicationPartBuilder implements IApplicationPartBuilder {
    constructor(partName: string, source: IIoCModule, result: Delayed<IApplicationPart>);
    // Implements IApplicationPartBuilder & IIoCContainerBuilder; build(): IApplicationPart
}

export class SetupIoCContainerBuilder implements IApplicationPartBuilder {
    constructor(appBuilder: IApplicationPartBuilder, iocBuilder: ISetupIoCContainerBuilder);
    continueWithoutAwaiting(): IIoCContainerBuilder;
    catch(errorHandler: SetupErrorHandlerDelegate): IIoCContainerBuilder;
    // Note: addPart is typed as addPart(path: string, configHandler: Constructor<IAppConfigureHandler>): IApplicationPartBuilder
}
```
- `addPart(path, configHandler)` registers `PartLoaderRoutingHandler` (`ServiceScope.container`). At match time it reads `data.values[options.partRouteValueName]` (default key `"part"`), throws `Missing route value named 'part'` if not a `string`, and calls `app.load(appName, data.route, configHandler)`.
- `addController(ctor)` registers `ctor` as scoped (`ServiceScope.container`) under `resolveServiceId(ctor)` AND registers a `ControllerRoutingHandler` (`ServiceScope.container`) for every `@RoutePath` method on `ctor`.
- `addAction(...)` registers `ActionRoutingHandler` or `ServiceRoutingHandler` (`ServiceScope.container`).
- **TypeScript chaining caveat**: `IApplicationPartBuilder` inherits `configure(): IIoCContainerBuilder`, `use()/setup()/setupMany(): ISetupIoCContainerBuilder`, and `build(): IIoCModule` from `IIoCContainerBuilder`. Even though at runtime `configure()` returns `this` and `use()/setup()/setupMany()` return `SetupIoCContainerBuilder`, TypeScript will not allow chaining `.addPart()`/`.addAction()`/`.addController()` directly after `.configure()` or `.setup()`. Call them as separate statements on `builder` (or chain them before `.configure()`).

---

## 4. `IPartRouteData`, `IContainerRouteData` & `IAmbientValues`

### Route Data Contracts
```ts
export type RouteValue = string | number | boolean | Date;
export type RouteValues = Record<string, RouteValue>;
export type SearchValues = { readonly [k: string]: string | ReadonlyArray<string> | undefined };
export type UrlValues = Record<string, string | string[] | number>;

export type RouteData = {
    readonly path: string;
    readonly route: Route;
    readonly values: RouteValues;
    readonly query: SearchValues;
};

export interface IRouteData {
    readonly path: string;
    readonly route: Route;
    readonly values: Readonly<RouteValues>;
    readonly query: Readonly<SearchValues>;
}

export const IContainerRouteData = AppServiceId<IContainerRouteData>("IContainerRouteData");
export type IContainerRouteData = IRouteData;

export const IPartRouteData = AppServiceId<IPartRouteData>("IPartRouteData");
export type IPartRouteData = IRouteData;
```

| Token | Backing Source | When Updated | Typical Usage |
| :--- | :--- | :--- | :--- |
| `IContainerRouteData` | Current part's `ContainerRouteData` (acts as `IRoutingObserver` + `IAmbientRouteValuesObserver`) | `onRoutingDidBegin` updates `_current`; `onRoutingDidFail` rolls back to `_previous`; `onDidAmbientValuesChange` merges `IAmbientValues` into `query` | Reading the route matched **by this part** (e.g., inside `IAppConfigureHandler` constructor of a child being loaded by this part, or `partResult`) |
| `IPartRouteData` | Parent part's `IContainerRouteData` (resolved in constructor via `part.parent?.services.get(IContainerRouteData)`) | Dynamically delegates getters (`path`, `route`, `values`, `query`) to parent's `IContainerRouteData` (returns empty defaults on root SPA) | Reading the route values that **loaded this child part** (e.g., `:part`, `:tenantId` from parent's `addPart(...)`) |

### `IAmbientValues` & `IAmbientRouteValuesObserver`
```ts
export const IAmbientValues = AppServiceId<IAmbientValues>("IAmbientValues");
export interface IAmbientValues {
    readonly values: SearchValues;
    setValues(values: SearchValues): void;
    coerceUrl(url: URL): void;
}

export const IAmbientRouteValuesObserver = AppServiceId<IAmbientRouteValuesObserver>("IAmbientRouteValuesObserver");
export interface IAmbientRouteValuesObserver {
    onDidAmbientValuesChange(): void;
}
```
- Registered once on root with `ServiceScope.both` by `DefaultApplicationConfigureHandler`.
- `setValues(values)` merges via `SearchValues.merge(this._values, values)` (keys set to `undefined` omit from stringification) and notifies all `IAmbientRouteValuesObserver`s down the active part chain (including `HistoryAmbientRouteValuesObserver`, which updates `history.replaceState` immediately, and each active part's `ContainerRouteData`).
- `coerceUrl(url)` merges `{ ...actualSearch, ...ambientValues }` onto `url.search` (ambient values override matching query params!).

### `SearchValues`, `UrlValues` & `RouteData` Helpers
- `RouteData.empty`: frozen empty `RouteData` (`{ path: "", route: Route.empty, values: {}, query: {} }`).
- `RouteData.create(route, defaultRouteValues, routeValues, searchValues)`: merges `{ ...defaultRouteValues, ...routeValues }`, resolves `path = route.resolve(mergedValues, false)`, and returns a `RouteData`.
- `RouteData.merge(data, values, search)`: returns a new `RouteData` merging `values` and `search` into `data` (preserving `path` and `route`).
- `SearchValues.empty`: frozen `{}`.
- `SearchValues.parse(search)`: parses query string into frozen `SearchValues`; repeated keys become `string[]`.
- `SearchValues.stringify(query, sort?)`: serializes to query string, omitting `undefined` entries (`SearchValues.toString` is `@deprecated`).
- `SearchValues.merge(left, right)`: deep clones and freezes `{ ...left, ...right }`.
- `SearchValues.areEquals(first, second)`: order-independent array comparison.
- `UrlValues.create(values, query, ambient)`: returns `structuredClone({ ...values, ...query, ...ambient })` (precedence: **ambient > query > route values**).

---

## 5. `ApplicationPartLifecycleHooks` & Decorators

```ts
export const IApplicationPartLifecycle = AppServiceId<IApplicationPartLifecycle>("IApplicationPartLifecycle");

export namespace ApplicationPartLifecycleHooks {
    export const setup = Symbol("setup");
    export const activated = Symbol("activated");
    export const deactivated = Symbol("deactivated");

    export function invoke(part: IApplicationPart, hook: ApplicationPartLifecycleHook): Promise<boolean>;
    export function hasAny(ctor: Constructor): boolean;
}

export type ApplicationPartLifecycleHook =
    | typeof ApplicationPartLifecycleHooks.setup
    | typeof ApplicationPartLifecycleHooks.activated
    | typeof ApplicationPartLifecycleHooks.deactivated;

export interface IApplicationPartLifecycle {
    [ApplicationPartLifecycleHooks.setup]?(app: IApplicationPart): Promise<void> | void;
    [ApplicationPartLifecycleHooks.activated]?(app: IApplicationPart): any;
    [ApplicationPartLifecycleHooks.deactivated]?(app: IApplicationPart): Promise<void> | void;
}

export type ApplicationPartLifecycleListener = (app: IApplicationPart) => any;

export const ApplicationPartSetup: MethodDecorator;
export const ApplicationPartActivated: MethodDecorator;
export const ApplicationPartDeactivated: MethodDecorator;

export function createApplicationPartLifecycleClassDecorator<T = any>(
    hook: ApplicationPartLifecycleHook,
    callback: ApplicationPartLifecycleListener
): (ctor: Constructor<T>) => void;
```

### Exact Execution Semantics
1. **Registration modes**:
   - **Explicit**: `@ServiceContract(IApplicationPartLifecycle)` registered under `IApplicationPartLifecycle`. Called directly by `ApplicationPartLifecycleHooks.invoke(part, hook)`. Does **not** get wrapped in `ApplicationPartLifecycleWrapper`, so returned `IDisposable`s are **not** auto-tracked.
   - **Implicit**: Any other singleton or scoped service whose prototype has `setup`, `activated`, or `deactivated` (via symbols, method decorators, or `createApplicationPartLifecycleClassDecorator`) is automatically wrapped in `ApplicationPartLifecycleWrapper` (`ServiceScope.container`).
   - **Transient services are forbidden**: Registering a transient service with lifecycle hooks throws `Error("Application Part Lifecycle cannot be managed for transient services")` during `build()`.
2. **Stacking multiple hooks on one class**: Applying multiple decorators for the same hook (e.g. a class decorator + `@ApplicationPartSetup` on a method) chains them sequentially in registration order (`await currentHook.call(this, app); await callback.call(this, app);`). Note that the combined wrapper returns `Promise<void>`, so individual returned `IDisposable` values are not collected when hooks are stacked. Decorating a non-function throws `Error("The decorated hook must be a function")`.
3. **Automatic `IDisposable` tracking (implicit services only)**:
   - Return an `IDisposable`, `Promise<IDisposable>`, `Iterable<IDisposable>`, or `AsyncIterable<IDisposable>` from `setup` → registered on the wrapper's `DisposableHost` and disposed when the `ApplicationPart` is disposed.
   - Return the same from `activated` → stored in `_activatedDisposables` and disposed via `IDisposable.safeDisposeAll()` immediately **before** the `deactivated` hook executes.
4. **Error handling**: `ApplicationPartLifecycleHooks.invoke()` uses `Promise.allSettled()`, logs each rejection via `ILogger.error`, and returns `false` if any hook rejected (never throws out of `invoke`).
5. **Deactivation order**: `ApplicationPart.desactivateCurrent()` walks `this -> activeChild -> ...`, reverses the list, and deactivates **bottom-up** (deepest active leaf first).
6. **Invocation timing**:
   - `setup` runs during `part.start()` (registered via `.setup(IApplicationPart, ...)` inside `createApplicationPartModule`). Note: any `builder.setup(...)` registered by the user runs **before** `ApplicationPartLifecycleHooks.setup` because `createApplicationPartModule` appends its `.setup()` after user configuration.
   - `activated` runs once on root inside `SinglePageApplication.start()`, and on child parts during `parent.load()` / `parent.activate()`.
   - `deactivated` runs when switching to a different sibling part, navigating to a non-wildcard route on the parent, navigating to a parent route whose child router does not match or does not re-activate a grandchild, or calling `parent.desactivate(name)`.

---

## 6. Complete Route Pattern Grammar & Matching

### Segment Grammar (`DefaultRouteParser`)

Routes are split on `/` (empty segments ignored, URL-decoded via `decodeURIComponent`). Each segment is parsed into one of 4 `IRouteSegment` types:

| Segment Form | Class | Position Rules | Behavior |
| :--- | :--- | :--- | :--- |
| `~` | `RelativeRouteSegment` | Index `0` only (throws otherwise) | Marks `route.relative = true`. Matches only when `cursor.relative === true` (child router delegation or `~/...` navigation). |
| `*` | `WildcardRouteSegment` | Last segment only (throws otherwise) | Marks `route.wildcard = true`. Allows unmatched trailing segments to be forwarded to `activeChild`'s router. |
| `:...` | `ValueRouteSegment` | Any non-meta position | Captures and converts a dynamic segment value into `RouteValues[name]`. |
| `literal` | `StaticRouteSegment` | Any non-meta position | Exact string equality (`segment === literal`). |

### Dynamic Segment Syntax

```text
:[typeIndicator]<name>[<validatorArgs>][?[defaultValue]]
```

#### Type Indicators (`DefaultUrlValueConverterFactory`)

| Indicator | Target Type | Converter | `canConvert` / `convert` | Default Behavior |
| :--- | :--- | :--- | :--- | :--- |
| *(none)* or `$` | `"string"` | `UrlStringValueConverter` | Always `true` / `decodeURIComponent(v)` | Default converter when no indicator matches |
| `+` | `"number"` | `UrlNumberValueConverter` | `!isNaN(+v)` / `parseFloat(v)` | Rejects non-numeric strings |
| `!` | `"boolean"` | `UrlBooleanValueConverter` | Exact match against true/false literals | Defaults to `"true"` / `"false"`. With `<trueVal\|falseVal>`, **must** have exactly 2 enum values (throws otherwise). |

#### Validator Arguments (`<...>`, `AnySegmentArguments` + `DefaultUrlValueValidatorFactory`)

| Syntax | `AnySegmentArguments` Tuple | Validator | Rules & Edge Cases |
| :--- | :--- | :--- | :--- |
| *(omitted)* or `<>` | `["none"]` | `null` | No extra validation beyond converter's `canConvert()`. |
| `<a\|b\|c>` | `["enum", "a", "b", "c"]` | `UrlEnumValidator` | Exact `Set.has(rawSegment)` match. Single value `<index>` acts as an enum of 1 (useful for optional static match `/:part<index>?index`). |
| `<min..max>` | `["range", min, max]` (`min: string, max: string`) | `UrlRangeValidator` | Inclusive `parseFloat(v) >= min && <= max`. Open-ended bounds supported: `<..50>` (`MIN_SAFE_INTEGER..50`), `<1..>` (`1..MAX_SAFE_INTEGER`), floats `<22.5..33.3>`. Only one `..` allowed (throws otherwise). |
| `<^regex$>` | `["regex", "^regex$"]` | `UrlRegexValidator` | **Must** start with `^` AND end with `$` (otherwise parsed as enum!). Tested against the raw segment via `new RegExp(regex).test(v)`. |

#### Optionality & Default Values (`?`)
- `?` must appear **after** `>` if `<args>` is present (`nullableIdx > argsEndIdx`).
- `:name?`: `optional = true`, `defaultValue = null`. If segment is absent, `values[name]` is **not set** (`undefined`).
- `:name?def`: `optional = true`, `defaultValue = converter.convert("def")`. If segment is absent, `values[name]` receives the converted default.
- **Important**: Default values are converted by the converter, **not** checked against `<validatorArgs>`. For example, `/:color<yellow|blue>?transparent` matches `undefined` (yielding `"transparent"`) and `"yellow"`/`"blue"`, while rejecting explicit `"/transparent"` in the URL.
- **Warning**: If a `<^regex$>` contains a `?` inside `<...>`, that works because `nullableIdx > argsEndIdx` checks only for `?` after `>`. However, `lastIndexOf("?")` is used, so avoid `?` inside default values.

### Router Resolution Rules (`DefaultRouter`)
- **Relative URL (`~/...` or `/~/...`)**: `Path.coerce()` strips leading `/` from `/~`. Evaluates strictly against the **current** part's `IRoutingTable` (`ctx.relative = true`), prepending `_rootPath` to produce the resolved `relativeUrl`.
- **Absolute URL (`/foo` or `https://...`)**: Delegates up to the **root** `IRouter` (`findRootService(IRouter, this._application)`).
- **Handler lookup order**:
  - Relative cursor: first matching route in `this._routingTable.getHandlers()` (registration order).
  - Non-relative cursor: scans `this._routingTable` and active descendants (`ApplicationPartUtils.scanActiveChildren(..., { includeSelfContainer: true, nested: true })`) in order, picking the first matching route.
- **Child delegation**: After the matched handler runs, if `activeChild` exists:
  - If `!ctx.data.route.wildcard` → deactivates `activeChild`'s active child (note: `deactivateChildren(currentChild)` deactivates `currentChild.activeChild`, not `currentChild` itself).
  - If `ctx.data.route.wildcard` → calls `childRouter.handle(root, cursor, ctx)`. If child doesn't match or `currentChild.childVersion` didn't increment, deactivates `currentChild.activeChild`.

### Routing Core & Extensibility Contracts (`src/routing`)
```ts
export const IRouter = AppServiceId<IRouter>("IRouter");
export interface IRouter {
    eval(path: string, defaults?: RouteValues): Promise<RoutingResult>;
}
export type RoutingResult = SuccessRoutingResult | FailureRoutingResult;
export interface SuccessRoutingResult { success: true; relativeUrl: string; }
export interface FailureRoutingResult { success: false; reason: string; }
export namespace RoutingResult {
    export function success(path: Path | string, search: SearchValues): SuccessRoutingResult;
    export function failure(reason: string): FailureRoutingResult;
}

export const IRouteParser = AppServiceId<IRouteParser>("IRouteParser");
export interface IRouteParser { parse(route: string): Iterable<IRouteSegment>; }

export interface IRouteSegment {
    match(segment: string | undefined): boolean;
    read(ctx: RouteResolutionCursor, values: RouteValues): void;
    resolve(values: RouteValues, consume?: boolean): string | null;
}

export const IRoutingTable = AppServiceId("IRoutingTable");
export interface IRoutingTable {
    getPaths(): Iterable<string>;
    getHandlers(): Iterable<readonly [Route, IRoutingHandler]>;
}

export const IRoutingHandler = AppServiceId<IRoutingHandler>("IRoutingHandler");
export interface IRoutingHandler {
    readonly path: string;
    handle(ctx: RoutingInvocationContext): Promise<void>;
}

export const IRoutingHandlerInvoker = AppServiceId<IRoutingHandlerInvoker>("IRoutingHandlerInvoker");
export interface IRoutingHandlerInvoker {
    invoke(cursor: RouteResolutionCursor, ctx: RoutingInvocationContext): Promise<boolean>;
}

export class Route implements Iterable<IRouteSegment> {
    static readonly empty: Route;
    readonly wildcard: boolean;
    readonly relative: boolean;
    constructor(segments: Iterable<IRouteSegment>);
    match(ctx: RouteResolutionCursor): boolean;
    getRouteValues(ctx: RouteResolutionCursor): RouteValues;
    resolve(values: RouteValues, consume?: boolean): string;
    toString(): string;
    [Symbol.iterator](): IterableIterator<IRouteSegment>;
}

export class RouteResolutionCursor implements Iterable<string> {
    readonly remaining: number;
    readonly relative: boolean;
    readonly remainingPath: string;
    readonly sourcePath: string;
    constructor(segments: Iterable<string>, relative: boolean);
    peek(offset?: number): string | undefined;
    shift(): string | undefined;
    toString(): string;
    [Symbol.iterator](): IterableIterator<string>;
    static read(url: string, options?: PathParsingOptions): RouteResolutionCursor;
}

export type RouteValueValidator = (value: string) => boolean; // exported helper type

export type NoneArguments = [type: "none"];
export type RangeArguments = [type: "range", min: string, max: string];
export type RegexArguments = [type: "regex", regex: string];
export type EnumArguments = [type: "enum", ...values: string[]];
export type SegmentArguments = RangeArguments | RegexArguments | EnumArguments;
export type AnySegmentArguments = SegmentArguments | NoneArguments;
export type SegmentArgumentType = SegmentArguments[0];
export namespace AnySegmentArguments {
    export const OPEN_CHAR = "<";
    export const CLOSE_CHAR = ">";
    export function parse(expression: string): AnySegmentArguments;
}

export interface IUrlValueConverter {
    readonly targetType: TypeOfResult;
    canConvert(value: string): boolean;
    convert(value: string): any;
    convertBack(value: RouteValue | null): string;
}
export const IUrlValueConverterFactory = AppServiceId<IUrlValueConverterFactory>("IUrlValueConverterFactory");
export interface IUrlValueConverterFactory {
    getDefaultConverter(): IUrlValueConverter;
    create(indicator: string, args: AnySegmentArguments): IUrlValueConverter | null;
}

export type RouterAction = (ctx: RoutingInvocationContext) => Promise<void> | void;
export type ServiceRouterAction<T = any> = (service: T, data: RouteData) => Promise<void> | void;

export type RoutingInvocationContext = {
    readonly sourcePath: string;
    readonly parent?: RoutingInvocationContext;
    readonly handler: IRoutingHandler;
    readonly data: RouteData;
    readonly app: IApplicationPart;
};

export interface IRoutingObserver {
    onRoutingDidBegin(ctx: RoutingInvocationContext): Promise<void>;
    onRoutingDidComplete(ctx: RoutingInvocationContext): Promise<void>;
    onRoutingDidFail(err: unknown, ctx: RoutingInvocationContext): Promise<void>;
}
```
Default concrete classes also exported from `"@aster-js/app"`: `DefaultRouter`, `DefaultRouteParser`, `DefaultRoutingTable`, `DefaultRoutingHandlerInvoker`, `ActionRoutingHandler`, `ServiceRoutingHandler`, `RoutingHandler`, `RouteTemplate`, `PartRouteData`, `ContainerRouteData`, `ContainerRouteDataRoutingObserverFactory`, `ContainerAmbientRouteValuesObserverFactory`, `AmbientValues`, `DefaultNavigationHandler`, `HistoryNavigationHandler`, `HyperlinkNavigationHandler`, `RelativeRouteSegment`, `WildcardRouteSegment`, `StaticRouteSegment`, `ValueRouteSegment`.

---

## 7. Routing Handlers, Controllers & `IRoutingResult`

### Non-Controller Routing Handlers
1. **Inline action**: `builder.addAction(path, (ctx: RoutingInvocationContext) => Promise<void> | void)` → `ActionRoutingHandler`.
2. **Service action**: `builder.addAction<T>(path, serviceId, (service: T, data: RouteData) => Promise<void> | void)` → `ServiceRoutingHandler`.
3. **Child part loader**: `builder.addPart(path, configHandler)` → `PartLoaderRoutingHandler` (requires `:part` route value by default).
4. **Custom handler class**: Extend `RoutingHandler` with `@RouteTemplate("/my-route")` and register under `IRoutingHandler`:
```ts
@ServiceContract(IRoutingHandler)
@RouteTemplate("/custom/:id")
export class CustomHandler extends RoutingHandler {
    async handle(ctx: RoutingInvocationContext): Promise<void> { /* ... */ }
}
```

### Controller Decorators & APIs
```ts
export const Controller: (baseRoute?: string) => ClassDecorator; // default "/"
export const RoutePath: (path: string) => MethodDecorator;
export const FromRoute: (name?: string) => ParameterDecorator;
export const FromSearch: (name?: string) => ParameterDecorator;
export const FromUrl: (name?: string) => ParameterDecorator;

export type ControllerRoute = {
    readonly serviceId: ServiceIdentifier;
    readonly target: Constructor;
    readonly relativePath: string;
    readonly propertyKey: string;
    readonly callback: Func<any[], ControllerRoutingResult>;
};
export namespace ControllerRoute {
    export function add(relativePath: string, target: Constructor, propertyKey: string, callback: Func<any[], Promise<IRoutingResult> | IRoutingResult>): void;
    export function resolveRoutingHandlers(ctor: Constructor): Iterable<Constructor<IRoutingHandler>>;
}

export type ControllerRouteValueAccessor = (data: RouteData, app: IApplicationPart) => any;
export type ControllerRouteParam = { readonly index: number; readonly accessor: ControllerRouteValueAccessor };
export namespace ControllerRouteParam {
    export function add(target: object, propertyKey: string, index: number, accessor: ControllerRouteValueAccessor): void;
    export function resolveValues<T>(controller: T, propertyKey: string, data: RouteData, app: IApplicationPart): any[];
}
```

#### Exact Parameter Decorator Semantics

| Decorator | With `name` | Without `name` | Precedence / Notes |
| :--- | :--- | :--- | :--- |
| `@FromRoute(name?)` | `data.values[name]` (typed: `string \| number \| boolean`) | `structuredClone(data.values)` (`RouteValues`) | Route path values only |
| `@FromSearch(name?)` | `data.query[name]` (does **NOT** read `IAmbientValues` when `name` is provided!) | `Object.assign(structuredClone(data.query), ambientValues)` (`SearchValues`) | `data.query` is raw query params (`string \| string[] \| undefined`) |
| `@FromUrl(name?)` | Checks in order: `ambientValues[name]` → `query[name]` → `values[name]` | `UrlValues.create(values, query, ambientValues)` | Precedence: **ambient > query > route** |

- `@Controller(baseRoute)`: concatenates `controllerConfig.baseRoute + route.relativePath` directly (e.g., `@Controller("/customers")` + `@RoutePath("/:+id")` → `"/customers/:+id"`). In child parts, use `@Controller("~")` or omit `@Controller` and prefix `@RoutePath("~/...")`.
- Custom parameter decorators: call `ControllerRouteParam.add(target, propertyKey, index, (data, app) => ...)` inside a `ParameterDecorator`.
- **Important**: `ControllerRouteParam.resolveValues` reverses the recorded parameter decorators (because TypeScript executes parameter decorators right-to-left) and maps them sequentially without using `param.index` as a sparse array slot — therefore **every parameter** of a `@RoutePath` method that receives values must be decorated (no undecorated parameters interspersed before decorated ones).

### `IRoutingResult` & `ControllerRoutingResult`
```ts
export interface IRoutingResult {
    exec(app: IApplicationPart): Promise<void>;
}

export type ControllerRoutingResult =
    | IRoutingResult
    | Iterable<IRoutingResult>
    | AsyncIterable<IRoutingResult>
    | Promise<IRoutingResult>;

export namespace ControllerRoutingResult {
    export function exec(result: ControllerRoutingResult | null | undefined, app: IApplicationPart): Promise<void>;
}
```

#### Built-In Result Factories

| Factory | Exact Signature | Behavior |
| :--- | :--- | :--- |
| `htmlResult` | `htmlResult(html: string \| HTMLElement, target: HTMLElement \| string, mode?: HtmlInsertionMode): IRoutingResult` | Wraps `string` in a new `<div>` (`innerHTML`), queries `document.querySelector(target)` if string (throws if not found), inserts via `replace` (default), `append`, or `prepend`. **Note:** `target` selector is resolved immediately when `htmlResult()` is called, not inside `exec()`. |
| `redirectResult` | `redirectResult(url: string): IRoutingResult` | Resolves `INavigationService` from `app.services` and awaits `nav.navigate(url)`. |
| `openResult` | `openResult(url: string, target?: string, features?: OpenWindowOptions): IRoutingResult` | Calls `window.open(url, target ?? "_blank", featuresString)`. `OpenWindowOptions`: `{ popup?, width?, height?, left?, top?, scrollbars?, noopener?, noreferrer? }`. |
| `partResult` | `partResult(name: string, configure: Constructor<IAppConfigureHandler> \| AppConfigureDelegate): IRoutingResult` | Reads `IContainerRouteData.route` from `app.services` and awaits `app.load(name, route, configure)`. |
| `aggregateResults` | `aggregateResults(...results: IRoutingResult[]): IRoutingResult` | Awaits each `result.exec(app)` sequentially. |

`HtmlInsertionMode` enum: `replace = 0`, `append = 1`, `prepend = 2`.

---

## 8. Navigation Service & Browser Handlers

### `INavigationService`
```ts
export const INavigationService = AppServiceId<INavigationService>("INavigationService");

export interface INavigationService {
    navigate(relativeUrl: string, replace?: boolean): Promise<void>;
}
```
- `DefaultNavigationService.navigate(relativeUrl, replace = false)`:
  1. Splits off `#hash` (if any).
  2. Calls `await this._router.eval(route)`.
  3. If `result.success`: builds `new URL(result.relativeUrl, location.origin)`, restores `url.hash`, calls `this._ambientValues.coerceUrl(url)`, and calls `history.replaceState` (if `replace === true`) or `history.pushState`.
  4. If `!result.success`: **throws `new Error(result.reason)`**.
- `SinglePageApplication.navigate(url, replace?)` delegates to the root part's `INavigationService`.
- Calling `INavigationService.navigate("~/sub")` from a **child** part's `services` evaluates `~/sub` relative to that child part's `_rootPath` and updates the browser URL to the full combined path!

### Browser Navigation Handlers (registered by `DefaultApplicationConfigureHandler`)
- **`DefaultNavigationHandler`**: On root `activated`, evaluates `location.pathname + location.search` via `IRouter.eval()`.
- **`HistoryNavigationHandler`**: On root `activated`, subscribes to `window` `"popstate"` and calls `router.eval(location.pathname + location.search, ev.state)`. Unsubscribes on `deactivated` / dispose.
- **`HyperlinkNavigationHandler`**: On root `activated`, listens for clicks on `document.body`, walks `ev.composedPath()` to find elements matching `RoutingOptions.linkTagSelectors` (default `"a"`), ignores missing `href` or external origins, calls `ev.preventDefault()` and `ev.stopPropagation()` (returning early without re-routing if `location.href === url.href`), evaluates `url.pathname + url.search`, coerces ambient values, and pushes state. If `!result.success && options.assignLocationForUnhandled` (default `true`), falls back to `location.assign(url)`.

---

## 9. Common Pitfalls & Anti-Patterns

1. **Calling `SinglePageApplication.create()` without `DefaultApplicationConfigureHandler`**: `create()` does NOT register browser navigation handlers, internal `RoutingOptions`, or `IAmbientValues`. Because `ContainerRouteData`, `DefaultNavigationService`, `PartLoaderRoutingHandler`, `@FromSearch()`, and `@FromUrl()` depend on `IAmbientValues` or `RoutingOptions`, always pass `DefaultApplicationConfigureHandler` to `create()` unless explicitly registering replacements.
2. **Omitting `:part` in `addPart()` routes**: `PartLoaderRoutingHandler` reads `data.values["part"]` (configured by internal `RoutingOptions.partRouteValueName`). A route like `builder.addPart("/admin/*", AdminModule)` will throw `Missing route value named 'part'`. Use `builder.addPart("/:part<admin>/*", AdminModule)` instead.
3. **Forgetting `/*` on parent routes or `~/` on child routes**: Without a trailing `/*` on the parent `addPart(...)`, child routers never receive remaining path segments. Without leading `~/` on child routes (`~/:view`, `~/`), those child routes still match relative delegation cursors, **but** they also remain eligible during root's absolute `scanActiveChildren` lookup and can accidentally match top-level URLs! Prefix child routes with `~/` to restrict them strictly to relative delegation / `~/` navigation.
4. **Confusing `IPartRouteData` and `IContainerRouteData`**: Inside a child part's services, `@IPartRouteData` holds the route values from the **parent** route that loaded the part, while `@IContainerRouteData` holds the route values matched **within** the child part itself. Inside a child's `IAppConfigureHandler` constructor (which is instantiated by the parent's `ServiceProvider`), use `@IContainerRouteData` to read the parent route values that triggered the load.
5. **Misspelling `desactivate` or `@Controller`**: The method on `IApplicationPart` is spelled `desactivate(name)` (not `deactivate`). The controller class decorator is `@Controller(baseRoute?)` (not `@ControllerRoute`, which is a type/namespace). Always start `@RoutePath` with `"/"` when combining with a `@Controller("/prefix")`, because `baseRoute + relativePath` is concatenated directly.
6. **Registering transient services with lifecycle hooks**: Any service using `ApplicationPartLifecycleHooks` or `@ApplicationPartSetup`/`Activated`/`Deactivated` MUST be registered as singleton or scoped (`addSingleton` / `addScoped`). Transient services throw during `build()`.
7. **Expecting `@FromSearch("key")` to return ambient values**: `@FromSearch("key")` reads `data.query["key"]` only; ambient values are merged only for `@FromSearch()` (no argument) and `@FromUrl("key")` / `@FromUrl()`. Also note `@FromUrl("key")` uses `Reflect.has`, so an ambient key explicitly set to `undefined` returns `undefined` instead of falling through to query/route values.
8. **Mixing undecorated parameters in `@RoutePath` methods**: Because `ControllerRouteParam.resolveValues()` builds the argument array by reversing decorated parameters in order (without indexing by `param.index`), decorate every parameter that precedes another decorated parameter.
9. **Returning iterables / async iterables from controllers (`AsyncResultStream` fallthrough)**: `AsyncResultStream` yields every item of an `Iterable`/`AsyncIterable` and then falls through to `yield result` itself, causing `ControllerRoutingResult.exec()` to invoke `item.exec(app)` on the generator object at the end (which fails inside `DefaultRoutingHandlerInvoker` and causes `router.eval()` to return `{ success: false }`, breaking `INavigationService.navigate()`). Prefer `aggregateResults(...results)` over generator `Iterable<IRoutingResult>` returns whenever navigation success status matters.
10. **Omitting `^` and `$` in regex route constraints**: `/:id<\d+>` is parsed as an **enum** with literal `"\\d+"`, NOT a regex. Always anchor regex constraints: `/:id<^\d+$>`.
11. **Numeric range constraints without `:+`**: `/:percent<0..100>` validates numerically via `parseFloat` but captures a `string`. Use `:+` (`/:+percent<0..100>`) to convert the captured value to a `number`. `:!` parses as `boolean`.
12. **Passing untrusted strings to `htmlResult()`**: `htmlResult(str, target)` assigns `container.innerHTML = str` directly, creating an XSS risk if used with unsanitized input. Use `@aster-js/view`'s `viewResult` / `templateResult` for safe reactive rendering.
13. **Not re-exported internal symbols**: `AppServiceId`, `RoutingOptions`, `defaultRoutingOptions`, `Path`, `PathParsingOptions`, `RoutingConstants`, `IUrlValueValidatorFactory`, `IUrlValueValidator`, `DefaultUrlValueConverterFactory`, `DefaultUrlValueValidatorFactory`, `DefaultNavigationService`, `PartLoaderRoutingHandler`, `HistoryAmbientRouteValuesObserver`, `ControllerRoutingHandler`, `ApplicationPartLifecycleWrapper`, `ApplicationPartUtils`, `ChildApplicationPart`, and `AsyncResultStream` are **not** re-exported from `@aster-js/app`'s root `src/index.ts`. Do not import them from `"@aster-js/app"`.
14. **Chaining `IApplicationPartBuilder` methods off `.configure()` / `.setup()` / `.use()`**: Because `IApplicationPartBuilder` inherits `configure(): IIoCContainerBuilder` and `use()/setup()/setupMany(): ISetupIoCContainerBuilder` from `@aster-js/ioc`, chaining `.addPart()` / `.addAction()` / `.addController()` directly off `.configure()` or `.setup()` fails TypeScript compilation. Call them as separate statements on `builder` (or chain them before `.configure()`).
15. **Registering custom `IRoutingObserver` or `IAmbientRouteValuesObserver` without re-registering `ContainerRouteData` factories**: Because `createApplicationPartModule` registers `ContainerRouteDataRoutingObserverFactory` and `ContainerAmbientRouteValuesObserverFactory` via `tryAddScopedFactory` *after* user `builder.configure(...)` callbacks run, registering your own `IRoutingObserver` (or `IAmbientRouteValuesObserver`) prevents the built-in factory from being added unless you also register `ContainerRouteDataRoutingObserverFactory` (or `ContainerAmbientRouteValuesObserverFactory`) explicitly.
16. **DI Constructor Parameter Ordering**: Follow the Aster.js convention for DI constructors: (1) non-service args, (2) `@Options(...)`, (3) domain services, (4) IoC services (`IServiceProvider`, `IIoCModule`), (5) `@ILogger` last.

---

## 10. Commands & Detailed Guides

```bash
npm run build   # Compile ESM (lib/esm) and CJS (lib/cjs)
npm test        # Compile tests, bundle via Rollup, run Karma
npm run debug   # Run Karma in debug mode (karma.debug.js)
npm run demo    # Build samples/spa/
```

For deep-dive guides with full examples, see:
- [`doc/application-parts-and-lifecycle.md`](./doc/application-parts-and-lifecycle.md)
- [`doc/routing-and-controllers.md`](./doc/routing-and-controllers.md)
