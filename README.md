# `@aster-js/app`

Modular, IoC-driven Single Page Application (SPA) framework built on `@aster-js/ioc` and `@aster-js/core` — organizing application services, scoped DI containers, and lifecycles into a route-driven hierarchy of `ApplicationPart`s.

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

## Key Features

- **Hierarchical `ApplicationPart` Containers**: Each application part is an isolated `@aster-js/ioc` `IIoCModule` with its own scoped services, routing table, and activation lifecycle.
- **Route-Driven Activation & Lifecycles**: Parts are lazily loaded on first match, activated when matched, and deactivated bottom-up when navigating away, with `setup`, `activated`, and `deactivated` hooks (symbol or decorator based) and automatic `IDisposable` cleanup.
- **Expressive Typed Routing**: Static segments, `:param` captures, typed converters (`:+num`, `:!bool`, `:$str`), constraints (`<a|b|c>` enums, `<min..max>` ranges, `<^regex$>` patterns), optional `?` defaults, relative `~/` routes, and trailing `/*` wildcards for child delegation.
- **Controllers & `IRoutingResult`**: Decouple route handling from rendering via `@Controller`, `@RoutePath`, `@FromRoute`, `@FromSearch`, `@FromUrl`, custom parameter decorators, and composable `IRoutingResult` actions (`htmlResult`, `redirectResult`, `openResult`, `partResult`, `aggregateResults`, or custom view results such as `@aster-js/view`'s `viewResult`).
- **Browser Navigation & Ambient Query Values**: Integrated `INavigationService`, History API (`popstate`), automatic `<a>` click interception, and `IAmbientValues` persisted across navigations.

## Installation

```bash
npm install @aster-js/app
```

## Quick Start

### Shortest Way (`SinglePageApplication.start`)

`SinglePageApplication.start()` creates the IoC kernel, registers `DefaultApplicationConfigureHandler` (routing options, browser history, hyperlink interception, ambient values), applies your callback or `IAppConfigureHandler`, builds the app, starts it, and activates the root part:

```ts
import { SinglePageApplication } from "@aster-js/app";

const app = await SinglePageApplication.start("Library", builder => {
    builder.configure(services => services.addSingleton(MyService));
    builder.addAction("/", ctx => console.info("Matched root route:", ctx.data.path));
});
```

### Explicit Lifecycle (`SinglePageApplication.create` + `build` + `start`)

Use `SinglePageApplication.create()` when you need a synchronous reference to the application instance before starting it (for example, exporting `app` so components can await `app.ready`):

```ts
import { SinglePageApplication, DefaultApplicationConfigureHandler } from "@aster-js/app";

const builder = SinglePageApplication.create("Library", DefaultApplicationConfigureHandler);

builder.configure(services => services.addSingleton(MyService));
builder.addAction("/", ctx => console.info("Matched:", ctx.data.path));

export const app = builder.build();
await app.start();
```

> **Note:** Unlike `SinglePageApplication.start()`, `SinglePageApplication.create()` does not add `DefaultApplicationConfigureHandler` automatically. Pass it explicitly when you want initial URL evaluation, `popstate`, hyperlink interception, and ambient values.

## Child `ApplicationPart`s & `IAppConfigureHandler`

Organize feature areas into modular `IAppConfigureHandler` classes using the `configure` symbol and nest them with `addPart()`. Mark parent routes with `/*` to delegate remaining segments to child parts, and prefix child routes with `~/` to match relative to the parent:

```ts
// src/modules/settings/configure-settings-module.ts
import { IAppConfigureHandler, configure, IApplicationPartBuilder, IApplicationPart } from "@aster-js/app";
import { DefaultSettingService } from "./default-setting-service";

export class ConfigureSettingsModule implements IAppConfigureHandler {
    [configure](builder: IApplicationPartBuilder, host?: IApplicationPart): void {
        builder.configure(services => services.addSingleton(DefaultSettingService));
    }
}
```

```ts
// src/modules/client/configure-client-module.ts
import { IAppConfigureHandler, configure, IApplicationPartBuilder, IApplicationPart } from "@aster-js/app";
import { ConfigureSettingsModule } from "../settings/configure-settings-module";

export class ConfigureClientModule implements IAppConfigureHandler {
    [configure](builder: IApplicationPartBuilder, host?: IApplicationPart): void {
        // "~/" matches relative to the parent part's consumed path
        builder.addPart("~/:part<settings>", ConfigureSettingsModule);
    }
}
```

```ts
// src/main.ts
import { SinglePageApplication } from "@aster-js/app";
import { ConfigureClientModule } from "./modules/client/configure-client-module";

// ":part" identifies the child part name; "/*" delegates remaining path segments
await SinglePageApplication.start("StoreApp", builder => {
    builder.addPart("/:part<client>/*", ConfigureClientModule);
});
```

## Lifecycle Hooks & Decorators

Any singleton or scoped service registered in an `ApplicationPart` can participate in its lifecycle using either `ApplicationPartLifecycleHooks` symbols or decorators:

- **`setup`** (`@ApplicationPartSetup`): Runs once when the part starts. Any `IDisposable` (or iterable of `IDisposable`s) returned is disposed when the part is disposed.
- **`activated`** (`@ApplicationPartActivated`): Runs each time the part becomes active. Any `IDisposable` (or iterable of `IDisposable`s) returned is disposed automatically before `deactivated` runs.
- **`deactivated`** (`@ApplicationPartDeactivated`): Runs when navigating away from the part.

```ts
import {
    IApplicationPart,
    IPartRouteData,
    IRouteData,
    ApplicationPartSetup,
    ApplicationPartActivated,
    ApplicationPartDeactivated
} from "@aster-js/app";
import { IRenderingService, IDataService } from "./services";
import { Setting } from "./models";

export class DefaultSettingService {
    private settings: Setting[] = [];

    constructor(
        @IPartRouteData private readonly routeData: IRouteData,
        @IRenderingService private readonly renderer: IRenderingService,
        @IDataService private readonly dataService: IDataService
    ) {}

    @ApplicationPartSetup
    async load(app: IApplicationPart): Promise<void> {
        const moduleName = String(this.routeData.values["part"]);
        this.settings = await this.dataService.load(moduleName);
    }

    @ApplicationPartActivated
    render(): Promise<void> {
        return this.renderer.renderView("settings", { settings: this.settings });
    }

    @ApplicationPartDeactivated
    destroy(): Promise<void> {
        return this.renderer.destroyView("settings");
    }
}
```

> Inject `@IPartRouteData` to read the parent route values that loaded the current part, and `@IContainerRouteData` to read the route values matched within the current part's own routing table.

## Routing Syntax & Constraints

Routes can be handled via `builder.addAction()`, `builder.addPart()`, `builder.addController()`, or custom `RoutingHandler` classes:

```ts
builder.addAction("/:action", ctx => {
    console.info(`Action ${ctx.data.values["action"]} called`);
});

builder.addAction<IRenderService>("/:view?index", IRenderService, (svc, data) => {
    svc.render(String(data.values["view"]));
});
```

| Syntax | Description | Example |
| :--- | :--- | :--- |
| `/static` | Exact static segment match | `/customers/detail` |
| `/:name` | Required string parameter (URL-decoded) | `/:slug` |
| `/:name?` / `/:name?def` | Optional parameter with optional default value | `/:page?index` |
| `/:+num` | Number parameter (`parseFloat`), optional range `<min..max>` | `/:+percent<0..100>?50` |
| `/:!flag` | Boolean parameter (`true\|false`), optional custom pair `<yes\|no>` | `/:!active<yes\|no>?yes` |
| `/:name<a\|b\|c>` | Enum constraint (only listed raw values match) | `/:tab<list\|grid>?list` |
| `/:name<^regex$>` | Full-segment regex constraint (must start with `^` and end with `$`) | `/:code<^[A-Z]{3}$>` |
| `~/...` | Relative route (must be first segment; restricts matching to relative child delegation or `~/` navigation) | `~/detail/:+id` |
| `/*` | Trailing wildcard (must be last segment; delegates remainder to child) | `/:part<admin>/*` |

## Controllers & `IRoutingResult`

Controllers bind route methods with `@Controller`, `@RoutePath`, and parameter decorators (`@FromRoute`, `@FromSearch`, `@FromUrl`), returning one or more `IRoutingResult` actions so routing logic stays independent of UI rendering:

```ts
// src/controllers/customer-controller.ts
import {
    Controller,
    RoutePath,
    FromRoute,
    FromSearch,
    IRoutingResult,
    htmlResult,
    redirectResult
} from "@aster-js/app";

@Controller("/customers")
export class CustomerController {
    @RoutePath("/")
    viewAll(@FromSearch("page") page?: string): IRoutingResult {
        const currentPage = page ? Number(page) : 1;
        return htmlResult(`<h1>Customers — Page ${currentPage}</h1>`, "#app");
    }

    @RoutePath("/detail/:+id")
    viewCustomer(@FromRoute("id") id: number): IRoutingResult {
        if (id <= 0) return redirectResult("/customers/");
        return htmlResult(`<h2>Customer #${id}</h2>`, "#app");
    }
}

// src/main.ts
import { SinglePageApplication } from "@aster-js/app";
import { CustomerController } from "./controllers/customer-controller";

await SinglePageApplication.start("Library", builder => {
    builder.addController(CustomerController);
});
```

### Built-In `IRoutingResult` Factories

- `htmlResult(html, target, mode?)` — Inserts an `HTMLElement` or HTML string into a target element or CSS selector (`HtmlInsertionMode.replace | append | prepend`). Never pass untrusted user input as an HTML string.
- `redirectResult(url)` — Navigates programmatically via `INavigationService.navigate(url)`.
- `openResult(url, target?, features?)` — Opens a URL in a new browser window/tab via `window.open`.
- `partResult(name, configure)` — Loads and activates a child `ApplicationPart` against the current container route.
- `aggregateResults(...results)` — Executes multiple `IRoutingResult` instances sequentially.

Implement `IRoutingResult` (`exec(app: IApplicationPart): Promise<void>`) to integrate any view layer (e.g., `@aster-js/view`'s `viewResult` / `templateResult`).

## AI-Ready Documentation

- **[`llms.txt`](./llms.txt)** — Concise LLM index & quick-start entry point.
- **[`AGENTS.md`](./AGENTS.md)** — Complete, self-contained AI coding-agent technical reference (all exported APIs, exact TypeScript signatures, service tokens, route grammar, controllers, lifecycle hooks, navigation, and pitfalls).

## Documentation Guides

| Guide | Topics Covered |
| :--- | :--- |
| [`doc/application-parts-and-lifecycle.md`](./doc/application-parts-and-lifecycle.md) | `SinglePageApplication`, `ApplicationPart` hierarchy, `IAppConfigureHandler`, `@UseConfigureMiddleware`, lifecycle hooks & decorators, disposable cleanup, scoped IoC services |
| [`doc/routing-and-controllers.md`](./doc/routing-and-controllers.md) | Complete route grammar, converters/validators, routing handlers, `IContainerRouteData` vs `IPartRouteData`, `IAmbientValues`, controllers, parameter binding, `IRoutingResult` authoring, navigation |

## Commands

```bash
npm run build   # Compile ESM (lib/esm) and CJS (lib/cjs) TypeScript builds
npm test        # Compile tests, bundle with Rollup, run Karma
npm run debug   # Run Karma in interactive debug mode
npm run demo    # Build the SPA sample under samples/spa/
```
