# Application Parts & Lifecycle

This guide explains how `@aster-js/app` structures an application as a tree of scoped `ApplicationPart` containers, how to configure parts with `IAppConfigureHandler` and middleware, how lifecycle hooks and disposable cleanup work, and how scoped IoC services interact across parent and child parts.

```mermaid
flowchart TD
    subgraph SPA["SinglePageApplication (Root ApplicationPart)"]
        K["IoCKernel — Core services (logger, clock)"]
        M0["IoCModule — App custom services"]
        R0{"Router"}
        K -.-> M0
        M0 --> R0
    end

    subgraph P1["ApplicationPart"]
        M1["IoCModule"] --> R1{"Router"}
        R1 -->|"~/do-stuff"| A1["Action / Controller"]
    end

    subgraph P2["ApplicationPart"]
        M2["IoCModule"] --> R2{"Router"}
    end

    subgraph P2A["Child ApplicationPart"]
        M2A["IoCModule"] --> R2A{"Router"}
        R2A -->|"~/do-stuff"| A2A["Action / Controller"]
    end

    subgraph P2B["Child ApplicationPart"]
        M2B["IoCModule"] --> R2B{"Router"}
        R2B -->|"~/do-stuff"| A2B["Action / Controller"]
    end

    R0 -->|"/:part/*"| P1
    R0 -->|"/:part/*"| P2
    R2 -->|"~/:part/*"| P2A
    R2 -->|"~/:part/*"| P2B
```

---

## Hierarchy & Mental Model

```mermaid
flowchart TD
    K["IoCKernel (ILogger, IClock)"] --> SPA["SinglePageApplication (root IApplicationPart)"]
    SPA --> A["Child Part: 'customers' (activeChild)"]
    SPA --> B["Child Part: 'admin' (cached, deactivated)"]
    A --> A1["Grandchild Part: 'orders' (activeChild)"]
    A --> A2["Grandchild Part: 'profile' (cached, deactivated)"]
```

Every `ApplicationPart` extends `DisposableHost` and implements `IApplicationPart` (which extends `@aster-js/ioc`'s `IIoCModule`):

- **Root**: `SinglePageApplication` is the root `ApplicationPart`, created beneath an `IoCKernel`.
- **Children**: Registered via `builder.addPart(path, configHandler)` (or loaded manually via `app.load()` / `partResult()`). Each child gets its own `IIoCModule` scope created via `parent.createChildScope(name)`.
- **Single Active Chain**: At any moment, each part tracks at most one `activeChild` and its `activeRoute`. Navigating to a sibling deactivates the previous active chain bottom-up and activates the target part (creating it if not yet loaded, or reusing the cached instance if it was loaded earlier).

---

## Bootstrapping a `SinglePageApplication`

### `SinglePageApplication.start()` (Recommended)

Creates the `IoCKernel`, applies `DefaultApplicationConfigureHandler` followed by your handler/callback, builds, starts, and activates the root part:

```ts
import { SinglePageApplication } from "@aster-js/app";

using app = await SinglePageApplication.start("MyApp", builder => {
    builder.configure(services => services.addSingleton(ApiClient));
    builder
        .addPart("/:part<dashboard>?dashboard/*", DashboardModule)
        .addPart("/:part<settings>/*", SettingsModule);
});
```

### `SinglePageApplication.create()` (Synchronous Reference)

Use `create()` when modules need a synchronous export of `app` before startup finishes:

```ts
import { asserts } from "@aster-js/core";
import { SinglePageApplication, DefaultApplicationConfigureHandler } from "@aster-js/app";

const builder = SinglePageApplication.create("MyApp", DefaultApplicationConfigureHandler);

builder.configure(services => services.addSingleton(ApiClient));

export const app = builder.build();
asserts.instanceOf(app, SinglePageApplication); // narrows IIoCModule -> SinglePageApplication if calling app.navigate()

// Elsewhere, consumers can await app.ready:
// await app.ready;

await app.start();
```

> **Important:** `SinglePageApplication.create()` does **not** automatically register `DefaultApplicationConfigureHandler` (which provides `IAmbientValues`, internal `RoutingOptions`, initial URL evaluation, `popstate`, and `<a>` interception). It also accepts only `Constructor<IAppConfigureHandler>` classes — wrap inline callbacks with `IAppConfigureHandler.create(...)` if passing them to `create()`.

---

## `IAppConfigureHandler` & Middleware

### Encapsulating Part Setup (`IAppConfigureHandler`)

Instead of passing inline callbacks everywhere, implement `IAppConfigureHandler` using the `configure` symbol. Handler classes are instantiated through the **parent part's** `IServiceProvider`, so they can inject parent services (including `@IContainerRouteData` to inspect the route that triggered the child load):

```ts
import {
    IAppConfigureHandler,
    IApplicationPartBuilder,
    IApplicationPart,
    IContainerRouteData,
    IRouteData,
    configure
} from "@aster-js/app";

export class CustomerModule implements IAppConfigureHandler {
    constructor(@IContainerRouteData private readonly _parentRoute: IRouteData) {}

    [configure](builder: IApplicationPartBuilder, host?: IApplicationPart): void {
        const tenant = this._parentRoute.values["tenant"];

        builder.configure(services => {
            services.addSingleton(CustomerRepository, { baseArgs: [tenant] });
        });
        builder.setup(CustomerRepository, repo => repo.warmCache());
        builder.addController(CustomerController);
    }
}
```

Helper methods on `IAppConfigureHandler`:
- `IAppConfigureHandler.create(delegate)` — wraps an `AppConfigureDelegate` function in a `CallbackConfigureHandler` subclass.
- `IAppConfigureHandler.resolve(handlerOrDelegate)` — returns the constructor unchanged if `configure in handler.prototype`, otherwise calls `create()`.

### Composing Reusable Setup (`IAppConfigureMiddleware` & `@UseConfigureMiddleware`)

Share cross-cutting configuration (auth, telemetry, view setup) across multiple `IAppConfigureHandler` classes using `@UseConfigureMiddleware`:

```ts
import {
    IAppConfigureMiddleware,
    IAppConfigureHandler,
    IApplicationPartBuilder,
    IApplicationPart,
    NextAppConfigureMiddlewareCallback,
    UseConfigureMiddleware,
    configure
} from "@aster-js/app";

export class FeatureTelemetryMiddleware implements IAppConfigureMiddleware {
    constructor(private readonly _featureName: string) {}

    [configure](
        builder: IApplicationPartBuilder,
        host: IApplicationPart | undefined,
        next: NextAppConfigureMiddlewareCallback
    ): void {
        builder.configure(s => s.addSingleton(TelemetryService, { baseArgs: [this._featureName] }));
        next(builder, host);
        builder.setup(TelemetryService, svc => svc.recordStartup());
    }
}

@UseConfigureMiddleware(FeatureTelemetryMiddleware, "billing")
export class BillingModule implements IAppConfigureHandler {
    [configure](builder: IApplicationPartBuilder): void {
        builder.addController(BillingController);
    }
}
```

### Builder Setup Chaining (`SetupIoCContainerBuilder`)

`IApplicationPartBuilder` extends `IIoCContainerBuilder` with `addPart`, `addController`, and `addAction` (all of which return `IApplicationPartBuilder`). At runtime, `use()`, `setup()`, and `setupMany()` return a `SetupIoCContainerBuilder` (which implements `IApplicationPartBuilder` plus `.catch(errorHandler)` and `.continueWithoutAwaiting()`), while `configure()` returns `this`.

> **TypeScript Note:** Because `IApplicationPartBuilder` inherits `configure(): IIoCContainerBuilder`, `use()/setup()/setupMany(): ISetupIoCContainerBuilder`, and `build(): IIoCModule` from `@aster-js/ioc`'s `IIoCContainerBuilder`, do **not** chain `addPart()`, `addController()`, or `addAction()` directly off `.configure()` or `.setup()`. Call them as separate statements on `builder` (or chain them before `.configure()`).

---

## Nesting Parts & Activation Behavior

Register child parts with `addPart(path, handler)`. The path **must** capture the child part name in `:part` (the default `partRouteValueName` configured by internal `RoutingOptions`), and **must** end with `/*` if the child part handles sub-routes:

```ts
await SinglePageApplication.start("Portal", builder => {
    builder.addPart("/:part<moon>/*", moon => {
        moon.addPart("~/:part<new|quarter|full>?full/*", phase => {
            phase.addPart("~/:part<rise|set>?rise", PhaseDetailModule);
        });
    });
    builder.addPart("/:part<sun>?sun", SunModule);
});
```

### What Happens on Navigation

1. **Initial load (`/`)**: Matches `/:part<sun>?sun` → loads and starts `"sun"` → invokes `setup` → invokes `activated`.
2. **Navigate to `/moon/full/rise`**:
   - Root matches `/:part<moon>/*` → deactivates `"sun"` → loads/starts/activates `"moon"`.
   - `"moon"` receives remaining cursor `/full/rise` → matches `~/:part<...>?full/*` → loads/starts/activates `"full"`.
   - `"full"` receives remaining cursor `/rise` → matches `~/:part<rise|set>?rise` → loads/starts/activates `"rise"`.
3. **Navigate back to `/sun`**:
   - Root matches `/:part<sun>?sun` → deactivates the active chain **bottom-up**: `"rise"` → `"full"` → `"moon"`.
   - `"sun"` is already cached in root's `_children` → re-activates `"sun"` (`setup` is **not** called again; `activated` **is** called again).
4. **Navigate from `/moon/full/rise` to `/moon` (parent stays active without re-activating a child)**:
   - `"moon"` is already active under the same `Route`, so `activate("moon", route)` increments `childVersion` without calling `deactivated` or `activated` on `"moon"`.
   - `"moon"`'s child router fails to match a grandchild (or matches a non-part action like `~/` without incrementing `"moon"`'s `childVersion`), so `"full"` (and `"rise"`) are deactivated bottom-up.

---

## Lifecycle Hooks (`setup`, `activated`, `deactivated`)

### Defining Hooks: Decorators vs Symbols

Both styles are equivalent and can even be combined on the same class:

```ts
import { IDisposable } from "@aster-js/core";
import { dom } from "@aster-js/dom";
import {
    IApplicationPart,
    ApplicationPartSetup,
    ApplicationPartActivated,
    ApplicationPartDeactivated
} from "@aster-js/app";

export class KeyboardShortcutService {
    @ApplicationPartSetup
    init(app: IApplicationPart): IDisposable {
        // Disposed when this ApplicationPart is disposed
        return IDisposable.create(() => console.info(`Disposing ${app.name} shortcuts`));
    }

    @ApplicationPartActivated
    *attachListeners(): Iterable<IDisposable> {
        // Automatically disposed right before `deactivated` runs!
        yield dom.on(window, "keydown", this.onKeyDown);
    }

    @ApplicationPartDeactivated
    onDeactivated(): void {
        console.info("Shortcuts suspended");
    }

    private onKeyDown = (ev: KeyboardEvent) => { /* ... */ };
}
```

Or using `ApplicationPartLifecycleHooks` symbols directly:

```ts
import { IApplicationPart, ApplicationPartLifecycleHooks, IApplicationPartLifecycle } from "@aster-js/app";

export class PollingService implements IApplicationPartLifecycle {
    async [ApplicationPartLifecycleHooks.setup](app: IApplicationPart): Promise<void> { /* ... */ }
    [ApplicationPartLifecycleHooks.activated](app: IApplicationPart): void { /* ... */ }
    async [ApplicationPartLifecycleHooks.deactivated](app: IApplicationPart): Promise<void> { /* ... */ }
}
```

### Custom Class Lifecycle Decorators

Use `createApplicationPartLifecycleClassDecorator` to attach reusable hooks at the class level. Multiple hooks registered for the same lifecycle event on one class run sequentially in registration order (note: stacking multiple hooks wraps them in an `async` function returning `Promise<void>`, so individual returned `IDisposable` values are not collected when hooks are stacked):

```ts
import {
    ApplicationPartLifecycleHooks,
    createApplicationPartLifecycleClassDecorator,
    IApplicationPart
} from "@aster-js/app";

const TrackPartActivation = createApplicationPartLifecycleClassDecorator(
    ApplicationPartLifecycleHooks.activated,
    function (app: IApplicationPart) {
        console.info(`Activated in part: ${app.name}`);
    }
);
```

### Implicit Wrapping vs Explicit `IApplicationPartLifecycle`

| Registration Style | How It's Registered | Auto-Disposes Returned `IDisposable`s? | Transient Allowed? |
| :--- | :--- | :---: | :---: |
| **Implicit** (any singleton/scoped service with hook symbols/decorators) | Auto-wrapped in `ApplicationPartLifecycleWrapper` during `build()` | **Yes** (`setup` disposables → part dispose; `activated` disposables → before `deactivated`) | **No** (throws during `build()`) |
| **Explicit** (`@ServiceContract(IApplicationPartLifecycle)`) | Registered directly under `IApplicationPartLifecycle` | **No** (manage your own `IDisposable` cleanup via `DisposableHost` or `[Symbol.dispose]`) | Not recommended (would instantiate per hook) |

### Startup Ordering: `builder.setup()` vs `ApplicationPartLifecycleHooks.setup`

When `part.start()` runs:
1. All user-registered `builder.use(...)` / `builder.setup(...)` / `builder.setupMany(...)` delegates execute in registration order.
2. `ApplicationPartLifecycleHooks.setup` executes on all lifecycle services in the part (`Promise.allSettled`).
3. When the part is activated (`SinglePageApplication.start()` for root, or `parent.load()` / `parent.activate()` for children), `ApplicationPartLifecycleHooks.activated` executes.

---

## Disposal & Cleanup

- `ApplicationPart` extends `DisposableHost`. Disposing a part (`IDisposable.safeDispose(part)`, `part[Symbol.dispose]()`, or `using app = ...`):
  1. Clears `_current` (`activeChild` / `activeRoute`).
  2. Disposes all cached child `ApplicationPart`s recursively.
  3. Disposes its own `IIoCModule`, which disposes all registered `IDisposable` services and `ApplicationPartLifecycleWrapper` instances (cleaning up any `IDisposable`s returned from `setup`).
  4. Unregisters itself from its parent's `_children` map automatically.
- To manually deactivate a child without disposing it, call `await parent.desactivate(childName)` (note exact spelling: `desactivate`).

---

## Scoped IoC Services Across Parts

`@aster-js/ioc` supports controlling service visibility across the parent/child container hierarchy via `ServiceScope`:

- **`ServiceScope.both` (default for singletons/scoped)**: Visible to the declaring part **and** all descendant parts. Use for shared services like API clients, auth state, or `IAmbientValues`.
- **`ServiceScope.container`**: Isolated strictly to the declaring `ApplicationPart`. Used by `@aster-js/app` for `IApplicationPart`, `IRouter`, `IRoutingTable`, `IContainerRouteData`, `IPartRouteData`, `INavigationService`, controllers, and routing handlers so each part owns its own routing state without leaking into children.

```ts
builder.configure(services => {
    // Shared with all descendant parts
    services.addSingleton(AuthService);

    // Scoped strictly to this ApplicationPart
    services.addScoped(LocalWorkspaceState, { scope: ServiceScope.container });
});
```

### Accessing Route Data in Scoped Services

```ts
export class FeatureService {
    constructor(
        @IPartRouteData private readonly _partRoute: IRouteData,         // Parent route that loaded this part
        @IContainerRouteData private readonly _localRoute: IRouteData,   // Route matched inside this part
        @IApplicationPart private readonly _part: IApplicationPart       // This part instance
    ) {}
}
```
