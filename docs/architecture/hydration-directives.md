# Hydration Directives

Hydration directives are HTML attributes on custom elements that tell revive _when_ to load an island's JavaScript. Every island needs at least one directive. These directives are provided by [`vite-plugin-shopify-theme-islands`](https://github.com/Rees1993/vite-plugin-shopify-theme-islands).

## Which directive should I use?

| Scenario | Directive |
|----------|-----------|
| Site header, cart drawer — needed early but not at paint | `client:idle` |
| Below-the-fold content — product recommendations, footer features | `client:visible` |
| Viewport-specific — mobile-only nav drawer | `client:media="(max-width: 1023px)"` |
| Low-priority — analytics, non-critical widgets | `client:defer` |
| Inert until engaged — expandable FAQ, tooltip | `client:interaction` |

```mermaid
flowchart TD
    A["Is the island above the fold?"] -->|Yes| B["Is it viewport-specific?"]
    A -->|No| C["Will the user scroll to it?"]
    B -->|Yes| D["client:media"]
    B -->|No| E["client:idle"]
    C -->|Yes| F["client:visible"]
    C -->|Maybe not| G["Is user interaction required?"]
    G -->|Yes| H["client:interaction"]
    G -->|No| I["client:defer"]
```

## Directive reference

| Directive | Syntax | Browser API | Timing | Per-element override |
|-----------|--------|-------------|--------|----------------------|
| Idle | `client:idle` | [`requestIdleCallback`](https://developer.mozilla.org/en-US/docs/Web/API/Window/requestIdleCallback) | After main thread is free (500ms timeout fallback) | `client:idle="2000"` — timeout in ms |
| Visible | `client:visible` | [`IntersectionObserver`](https://developer.mozilla.org/en-US/docs/Web/API/IntersectionObserver) | Within 200px of the viewport | `client:visible="0px"` — overrides `rootMargin` |
| Media | `client:media="(query)"` | [`matchMedia`](https://developer.mozilla.org/en-US/docs/Web/API/Window/matchMedia) | When the media query matches | — |
| Defer | `client:defer` | `setTimeout` | After a fixed 3000 ms delay | `client:defer="1000"` — delay in ms |
| Interaction | `client:interaction` | Event listeners | On `mouseenter`, `touchstart`, or `focusin` | `client:interaction="mouseenter"` — subset of supported events |

### `client:idle`

Loads when the browser's main thread is free. Falls back to a 500ms timeout if `requestIdleCallback` isn't available or hasn't fired.

```liquid
<sticky-header client:idle>
  <!-- Header markup -->
</sticky-header>
```

### `client:visible`

Loads when the element enters (or nears) the viewport. The 200px `rootMargin` starts loading slightly before the element is visible.

```liquid
<product-recommendations client:visible>
  <!-- Recommendations -->
</product-recommendations>
```

### `client:media="(query)"`

Loads only when a CSS media query matches. If the viewport changes to match later, the island loads then.

```liquid
<header-drawer client:media="(max-width: 1023px)">
  <!-- Mobile menu drawer — JS never loads on desktop -->
</header-drawer>
```

The query must include parentheses: `client:media="(max-width: 1023px)"`, not `client:media="max-width: 1023px"`.

### `client:defer`

Loads after a fixed delay. The default is 3000 ms; pass a value (`client:defer="1000"`) to override on a single element. Invalid values warn and fall back to the configured default. Unlike `client:idle`, which waits for genuine browser idle time, `client:defer` always waits the exact number of milliseconds.

```liquid
<island-demo-defer client:defer>
  <!-- Low-priority content — loads after 3s -->
</island-demo-defer>

<island-demo-defer client:defer="1000">
  <!-- Same, but with a 1s delay -->
</island-demo-defer>
```

### `client:interaction`

Loads on first `mouseenter`, `touchstart`, or `focusin`. The triggering event fires _before_ hydration completes, so design the HTML to provide appropriate feedback in the non-hydrated state.

```liquid
<island-demo-interaction client:interaction>
  <!-- Loads on first hover/touch/focus -->
</island-demo-interaction>
```

Narrow the events per element by passing a subset (`mouseenter`, `touchstart`, `focusin` are the only supported tokens):

```liquid
<cart-flyout client:interaction="mouseenter">
  <!-- Hover only — no touch or focus -->
</cart-flyout>
```

Unsupported tokens warn and are ignored; if no supported tokens remain, the runtime falls back to the configured default events.

## Combining directives

An element can carry multiple directives. They resolve **sequentially** in a fixed order — `visible → media → idle → defer → interaction → custom` — and each gate must pass before the next is evaluated (AND semantics, not first-to-fire).

```liquid
<!-- Must scroll into viewport, then wait for hover/touch/focus before loading -->
<mega-menu client:visible client:interaction>
  <!-- ... -->
</mega-menu>

<!-- Must scroll into viewport, then wait for the browser to be idle -->
<heavy-widget client:visible client:idle>
  <!-- ... -->
</heavy-widget>
```

Because each gate is only wired after the previous one resolves, `client:interaction` listeners are never attached to elements that haven't yet entered the viewport.

## Custom directives

Register your own gates via the plugin's `directives.custom` option to support conditions like URL-hash matches, network quality, or feature flags. A custom directive receives a `load()` callback plus an `AbortSignal` and `onCleanup` helper, so it can wire and tear down its own listeners cleanly. See the plugin README for the full `ClientDirective` signature and registration pattern.

Custom directives always run **after** all built-in gates on the element have passed. Multiple custom directives on the same element also AND together — every one must call `load()` before the island activates.

## Child island cascade

A child island nested inside an unloaded parent stays inert until the parent's module resolves. The runtime then re-walks the parent's subtree and the children activate with their own directives.

```liquid
<product-form client:visible>
  <!-- tab-switcher waits for product-form's module before its own gates evaluate -->
  <tab-switcher client:idle></tab-switcher>
</product-form>
```

## How directives are parsed

The runtime reads each element's `client:*` attributes once and chains them in the canonical order above. If no `client:*` attribute is present on a recognized custom element, the runtime loads the island immediately (no gate). If a built-in attribute has an invalid value (e.g. `client:idle="abc"`), the runtime warns and falls back to the configured default for that directive.

Directives are standard HTML attributes — Liquid passes them through without modification. They work in sections, blocks, and snippets:

```liquid
<variant-radios client:idle {{ block.shopify_attributes }}>
  <!-- Variant radio buttons -->
</variant-radios>
```

## Next steps

- [Islands Architecture](./islands) — How the revive runtime works
- [Creating Islands](/assets/creating-islands) — Build a new island step by step
- [Build Pipeline](./build-pipeline) — How Vite processes islands for production
