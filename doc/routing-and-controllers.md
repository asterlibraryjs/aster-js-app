# Routing & Controllers

This guide covers the complete `@aster-js/app` routing pipeline: route pattern grammar, typed converters and validators, routing handlers, `IContainerRouteData` vs `IPartRouteData`, `IAmbientValues`, controllers, parameter binding, `IRoutingResult` authoring, and `INavigationService`.

---

## Routing Pipeline Overview

```mermaid
flowchart LR
    U["URL / INavigationService / Click / popstate"] --> R["DefaultRouter.eval()"]
    R --> T["IRoutingTable (Route[] via DefaultRouteParser)"]
    T --> M["First Matching Route"]
    M --> I["DefaultRoutingHandlerInvoker"]
    I --> O["IRoutingObserver (ContainerRouteData)"]
    I --> H["IRoutingHandler (Action / Service / PartLoader / Controller)"]
    H --> C{"Wildcard /* & activeChild?"}
    C -- "Yes" --> CR["Child DefaultRouter.handle()"]
    C -- "No" --> D["Deactivate unused descendants"]
```

1. **Parsing**: `DefaultRoutingTable` resolves all `IRoutingHandler` services registered in the current `ApplicationPart` and parses each handler's `path` once through `IRouteParser` (`DefaultRouteParser`) into a `Route`.
2. **Matching**: `DefaultRouter` wraps the incoming path in a `RouteResolutionCursor` and finds the first matching `[Route, IRoutingHandler]`.
3. **Invocation & Observers**: `DefaultRoutingHandlerInvoker` notifies all `IRoutingObserver`s (`onRoutingDidBegin`), invokes `handler.handle(ctx)`, and notifies `onRoutingDidComplete` (or `onRoutingDidFail` on error).
4. **Child Delegation**: If the matched route ends with `/*` and the part has an `activeChild`, `DefaultRouter` passes the remaining cursor segments to the child part's `DefaultRouter.handle()`.

---

## Complete Route Pattern Grammar

Routes are split on `/` (leading/trailing/repeated slashes are ignored, and each segment is URL-decoded via `decodeURIComponent`).

### Meta & Static Segments

| Pattern | Meaning | Constraints |
| :--- | :--- | :--- |
| `/customers/detail` | Exact static segment match (`StaticRouteSegment`) | Case-sensitive exact equality |
| `~/...` | Relative route (`RelativeRouteSegment`) | **Must be index 0**; throws otherwise. Restricts matching strictly to relative cursors (child part delegation or `~/...` navigation), preventing accidental matches during root's top-level `scanActiveChildren` lookup. |
| `.../*` | Trailing wildcard (`WildcardRouteSegment`) | **Must be last segment**; throws otherwise. Allows extra trailing segments for child part delegation. |

### Dynamic Parameter Segments (`ValueRouteSegment`)

Full grammar:

```text
:[typeIndicator]<name>[<validatorArgs>][?[defaultValue]]
```

#### 1. Type Indicators

| Indicator | Parsed Type | Examples | Notes |
| :--- | :--- | :--- | :--- |
| *(none)* or `$` | `string` | `/:slug`, `/:$slug` | Matches any non-empty segment; URL-decoded. |
| `+` | `number` | `/:+id`, `/:+price?9.99` | Requires `!isNaN(+segment)`; converted via `parseFloat`. |
| `!` | `boolean` | `/:!enabled?true`, `/:!mode<yes\|no>?yes` | Defaults to `"true"` / `"false"`. With `<trueVal\|falseVal>`, requires **exact count of 2** values. |

#### 2. Validator Constraints (`<...>`)

| Constraint | Syntax | Examples | Details |
| :--- | :--- | :--- | :--- |
| **Enum** | `<val1\|val2\|...>` | `/:tab<overview\|specs\|reviews>` | Exact match against the listed raw segment strings. A single-item enum like `/:part<admin>` constrains the segment to that exact literal while still capturing it in `values["part"]`. |
| **Numeric Range** | `<min..max>` | `/:+page<1..100>`, `/:+limit<..50>`, `/:+min<10..>`, `/:+temp<-5.5..42.5>` | Inclusive (`>= min && <= max`). Omitting `min` defaults to `Number.MIN_SAFE_INTEGER`; omitting `max` defaults to `Number.MAX_SAFE_INTEGER`. Only one `..` is permitted. |
| **Anchored Regex** | `<^pattern$>` | `/:code<^[A-Z]{2,4}$>`, `/:id<^item-[0-9]+$>` | **Must** start with `^` and end with `$`. Without both anchors, `<...>` is interpreted as an enum! |

#### 3. Optional Segments & Defaults (`?`)

- `/:name?` — Optional with no default (`defaultValue === null`). When omitted from the URL, `data.values["name"]` is `undefined`.
- `/:name?overview` — Optional with default. When omitted, `data.values["name"]` is `"overview"`.
- `/:+page<1..100>?1` — Default `"1"` is passed through the number converter → `1`.
- `/:!flag<yes|no>?yes` — Default `"yes"` is passed through the boolean converter → `true`.
- **Note on defaults vs validators**: Defaults are converted by the converter, **not** validated by `<...>`. Thus `/:color<yellow|blue>?transparent` matches `/` (producing `"transparent"`) and `/yellow`, while rejecting `/transparent`.

### Custom Value Converters

Because `ApplicationPart` registers built-in routing services with `tryAdd*`, registering your own `IUrlValueConverterFactory` in `builder.configure(...)` overrides `DefaultUrlValueConverterFactory` and lets you introduce custom type indicators (for example, `:` prefix `@` for ISO dates):

```ts
import {
    IUrlValueConverter,
    IUrlValueConverterFactory,
    AnySegmentArguments,
    RouteValue
} from "@aster-js/app";
import { ServiceContract } from "@aster-js/ioc";
import { TypeOfResult } from "@aster-js/core";

class IsoDateConverter implements IUrlValueConverter {
    readonly targetType: TypeOfResult = "object";
    canConvert(value: string): boolean { return !Number.isNaN(Date.parse(value)); }
    convert(value: string): Date { return new Date(value); }
    convertBack(value: RouteValue | null): string {
        return value instanceof Date ? value.toISOString() : String(value ?? "");
    }
}

@ServiceContract(IUrlValueConverterFactory)
class CustomUrlValueConverterFactory implements IUrlValueConverterFactory {
    private readonly _stringConverter: IUrlValueConverter = {
        targetType: "string",
        canConvert: () => true,
        convert: v => decodeURIComponent(v),
        convertBack: v => encodeURIComponent(String(v ?? ""))
    };
    private readonly _dateConverter = new IsoDateConverter();

    getDefaultConverter(): IUrlValueConverter {
        return this._stringConverter;
    }

    create(indicator: string, _args: AnySegmentArguments): IUrlValueConverter | null {
        if (indicator === "@") return this._dateConverter;
        return null;
    }
}

// Register before build() to override the built-in tryAddSingleton default:
builder.configure(services => services.addSingleton(CustomUrlValueConverterFactory));
```

---

## Registering Route Handlers

### 1. Inline & Service Actions (`builder.addAction`)

```ts
// Inline callback receiving RoutingInvocationContext
builder.addAction("/docs/:slug", ctx => {
    console.info(ctx.data.values["slug"], ctx.data.query["version"]);
});

// Service-bound callback receiving resolved service + RouteData
builder.addAction<IDocService>("/docs/:slug", IDocService, (docs, data) => {
    return docs.open(String(data.values["slug"]));
});
```

### 2. Custom `RoutingHandler` Classes (`@RouteTemplate`)

```ts
import { IRoutingHandler, RoutingHandler, RouteTemplate, RoutingInvocationContext } from "@aster-js/app";
import { ServiceContract } from "@aster-js/ioc";

@ServiceContract(IRoutingHandler)
@RouteTemplate("/reports/:+year<2020..2030>")
export class AnnualReportHandler extends RoutingHandler {
    constructor(@IReportService private readonly _reports: IReportService) {
        super();
    }

    async handle({ data }: RoutingInvocationContext): Promise<void> {
        await this._reports.loadYear(Number(data.values["year"]));
    }
}

// Register in builder:
builder.configure(services => services.addScoped(AnnualReportHandler));
```

### 3. Observing Routing (`IRoutingObserver`)

Register services under `IRoutingObserver` to trace, log, or guard route invocations:

```ts
import {
    ContainerRouteDataRoutingObserverFactory,
    IRoutingObserver,
    RoutingInvocationContext
} from "@aster-js/app";
import { ILogger, ServiceContract, ServiceScope } from "@aster-js/ioc";

@ServiceContract(IRoutingObserver)
export class TelemetryRoutingObserver implements IRoutingObserver {
    constructor(@ILogger private readonly _logger: ILogger) {}

    async onRoutingDidBegin(ctx: RoutingInvocationContext): Promise<void> {
        this._logger.debug("Routing begin: {path}", ctx.sourcePath);
    }
    async onRoutingDidComplete(ctx: RoutingInvocationContext): Promise<void> {
        this._logger.debug("Routing complete: {path}", ctx.sourcePath);
    }
    async onRoutingDidFail(err: unknown, ctx: RoutingInvocationContext): Promise<void> {
        this._logger.error(err, "Routing failed: {path}", ctx.sourcePath);
    }
}

// Register BOTH your observer and ContainerRouteDataRoutingObserverFactory:
builder.configure(services => {
    services
        .addScopedFactory(ContainerRouteDataRoutingObserverFactory, { scope: ServiceScope.container })
        .addScoped(TelemetryRoutingObserver, { scope: ServiceScope.container });
});
```

> **Important:** `@aster-js/app` registers `ContainerRouteDataRoutingObserverFactory` using `tryAddScopedFactory` *after* your `builder.configure(...)` callbacks run. Because `tryAddScopedFactory` skips registration whenever `IRoutingObserver` already exists in the container, registering a custom `IRoutingObserver` without also registering `ContainerRouteDataRoutingObserverFactory` will prevent `IContainerRouteData` from updating in that part. (The same applies to `IAmbientRouteValuesObserver` and `ContainerAmbientRouteValuesObserverFactory`.)

---

## Route Data & Ambient Query Values

### `IContainerRouteData` vs `IPartRouteData`

Both implement `IRouteData` (`path`, `route`, `values`, `query`):

- **`IContainerRouteData`**: Updated by `ContainerRouteData` (an `IRoutingObserver`) whenever a route matches **inside the current `ApplicationPart`**. If a handler throws, `onRoutingDidFail` automatically rolls it back to the previous `RouteData`.
- **`IPartRouteData`**: Delegates to the **parent part's** `IContainerRouteData` — giving services inside a child part access to the route values that loaded the child part.

### `IAmbientValues`

Ambient values are persistent query parameters automatically appended to every navigation URL and merged into `IContainerRouteData.query`:

```ts
import { IAmbientValues } from "@aster-js/app";

const ambient = app.services.get(IAmbientValues, true);
ambient.setValues({ theme: "dark", locale: "en-US" });
```

Calling `setValues()`:
1. Merges the new values into the existing ambient bag (`SearchValues.merge`). Pass `undefined` for a key to stop emitting it in URLs.
2. Notifies every `IAmbientRouteValuesObserver` down the active part chain — immediately updating the browser URL via `HistoryAmbientRouteValuesObserver` (`history.replaceState`) and updating each active part's `ContainerRouteData`.

---

## Controllers & Parameter Binding

Controllers separate route handling and parameter extraction from rendering via `IRoutingResult`.

```ts
import {
    Controller,
    RoutePath,
    FromRoute,
    FromSearch,
    FromUrl,
    RouteValues,
    SearchValues,
    UrlValues,
    IRoutingResult,
    htmlResult
} from "@aster-js/app";

@Controller("/customers")
export class CustomerController {
    constructor(@ICustomerApi private readonly _api: ICustomerApi) {}

    @RoutePath("/:+customerId/orders/:+orderId")
    async showOrder(
        @FromRoute("customerId") customerId: number,
        @FromRoute("orderId") orderId: number,
        @FromSearch("tab") tab?: string,
        @FromUrl("currency") currency?: string,
        @FromRoute() allRouteValues?: RouteValues,
        @FromSearch() allQueryAndAmbient?: SearchValues,
        @FromUrl() allUrlValues?: UrlValues
    ): Promise<IRoutingResult> {
        const order = await this._api.getOrder(customerId, orderId);
        return htmlResult(`<h2>Order #${order.id} (${tab ?? "summary"}, ${currency ?? "USD"})</h2>`, "#app");
    }
}
```

Register the controller on an `IApplicationPartBuilder`:

```ts
builder.addController(CustomerController);
```

### Parameter Decorator Behavior

| Decorator | Specific Key (`"foo"`) | Whole Bag (no argument) |
| :--- | :--- | :--- |
| `@FromRoute` | `data.values["foo"]` | `structuredClone(data.values)` |
| `@FromSearch` | `data.query["foo"]` *(query string only, not ambient)* | `{ ...structuredClone(data.query), ...ambientValues }` |
| `@FromUrl` | First present of: `ambientValues["foo"]` → `data.query["foo"]` → `data.values["foo"]` | `UrlValues.create(values, query, ambientValues)` |

> **Important:** Decorate **all** parameters in a `@RoutePath` method up to the last decorated parameter. `ControllerRouteParam.resolveValues()` evaluates decorated parameters in declaration order without padding undecorated gaps.

### Authoring Custom Parameter Decorators

Use `ControllerRouteParam.add()` to create reusable parameter decorators that read from `RouteData` or `IApplicationPart`:

```ts
import { asserts } from "@aster-js/core";
import { ControllerRouteParam, IApplicationPart, RouteData } from "@aster-js/app";

export const CurrentPartName: ParameterDecorator = (target, propertyKey, index) => {
    asserts.ofType(propertyKey, "string");
    ControllerRouteParam.add(
        target,
        propertyKey,
        index,
        (_data: RouteData, app: IApplicationPart) => app.name
    );
};
```

### Controllers in Child `ApplicationPart`s

`@Controller(baseRoute)` concatenates `baseRoute + routePath` directly, so always start `@RoutePath` with `"/"` when combining with a prefix like `@Controller("/customers")`. In child parts, prefix `@RoutePath` (or `@Controller("~")`) with `~` so the routes match only relative delegation cursors and cannot accidentally match top-level URLs:

```ts
@Controller("~")
export class CustomerChildController {
    @RoutePath("/")
    index(): IRoutingResult {
        return htmlResult("<h1>Customer Overview</h1>", "#content");
    }

    @RoutePath("/detail/:+id")
    detail(@FromRoute("id") id: number): IRoutingResult {
        return htmlResult(`<h2>Detail #${id}</h2>`, "#content");
    }
}
```

---

## `IRoutingResult` & `ControllerRoutingResult`

Every controller method can return `void`, `null`/`undefined`, an `IRoutingResult`, `Promise<IRoutingResult>`, `Iterable<IRoutingResult>`, or `AsyncIterable<IRoutingResult>`.

### Built-In Results

```ts
import {
    htmlResult,
    HtmlInsertionMode,
    redirectResult,
    openResult,
    partResult,
    aggregateResults
} from "@aster-js/app";

// 1. Insert HTML or an HTMLElement (replace | append | prepend)
htmlResult("<p>Loaded</p>", "#main", HtmlInsertionMode.replace);

// 2. Navigate to another route via INavigationService
redirectResult("/customers/");

// 3. Open in a new window/tab
openResult("https://example.com/help", "_blank", { popup: true, width: 800, height: 600, noopener: true });

// 4. Load and activate a child ApplicationPart for the current route
partResult("billing", BillingConfigureHandler);

// 5. Compose multiple results sequentially (recommended)
aggregateResults(
    htmlResult("<h1>Customers</h1>", "#header"),
    htmlResult("<p>List goes here</p>", "#main")
);
```

> **Notes on `htmlResult`:** When passing a `string` as `html`, `htmlResult()` wraps it in a new `<div>` via `innerHTML` — never pass unsanitized user input. When passing a CSS selector string as `target`, `document.querySelector(target)` is resolved eagerly when `htmlResult()` is called (not inside `exec()`) and throws `Container query selector returns no element: <selector>` if no match is found.

> **Tip on Composing Multiple Results:** Prefer `aggregateResults(r1, r2, ...)` over returning a generator `Iterable<IRoutingResult>` / `AsyncIterable<IRoutingResult>`. Due to `AsyncResultStream` yielding the container object after iteration, generator results log an error at the end of execution and cause `IRouter.eval()` to return `{ success: false }`, whereas `aggregateResults(...)` executes cleanly and preserves `{ success: true }`.

### Authoring a Custom `IRoutingResult`

Implement the single `exec(app: IApplicationPart): Promise<void>` method to integrate any UI renderer or domain action:

```ts
import { Constructor } from "@aster-js/core";
import { IApplicationPart, IRoutingResult } from "@aster-js/app";
import { IModalService } from "./services";

export class ModalResult<TProps> implements IRoutingResult {
    constructor(
        private readonly _component: Constructor,
        private readonly _props: TProps
    ) {}

    async exec(app: IApplicationPart): Promise<void> {
        const modals = app.services.get(IModalService, true);
        await modals.open(this._component, this._props);
    }
}

export function modalResult<TProps>(component: Constructor, props: TProps): IRoutingResult {
    return new ModalResult(component, props);
}
```

---

## Programmatic & Browser Navigation

### `INavigationService`

Inject `@INavigationService` into any service or call `app.navigate(url, replace?)` on the root `SinglePageApplication`:

```ts
import { INavigationService } from "@aster-js/app";

export class ToolbarService {
    constructor(@INavigationService private readonly _nav: INavigationService) {}

    // Absolute navigation (delegates to root router)
    goHome(): Promise<void> {
        return this._nav.navigate("/");
    }

    // Relative navigation from inside a child ApplicationPart
    openChildTab(tab: string): Promise<void> {
        return this._nav.navigate(`~/${tab}`, true); // replaceState
    }
}
```

- Preserves `#hash` fragments, normalizes resolved paths with leading/trailing slashes (e.g., `"/customers/detail/"`), and appends `IAmbientValues` automatically.
- Throws an `Error` with `result.reason` if no route matches or the handler fails.

### Browser Integration (`DefaultApplicationConfigureHandler`)

When started via `SinglePageApplication.start()` (or `create(..., DefaultApplicationConfigureHandler)`), three lifecycle handlers wire the browser automatically:

- **`DefaultNavigationHandler`**: Evaluates `location.pathname + location.search` on startup.
- **`HistoryNavigationHandler`**: Listens to `window` `"popstate"` events for Back/Forward navigation.
- **`HyperlinkNavigationHandler`**: Intercepts same-origin `<a>` clicks on `document.body` (walking `ev.composedPath()`, so Shadow DOM links are supported), calls `preventDefault()` / `stopPropagation()` (returning early without re-routing if the clicked URL matches `location.href`), evaluates the route, updates History API, and falls back to `location.assign(url)` if unhandled.
