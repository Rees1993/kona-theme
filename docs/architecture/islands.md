# Islands Architecture

Liquid renders complete HTML on the server. Only the interactive parts of the page — the "islands" — receive JavaScript. Each island hydrates independently, on its own schedule, with its own module.

This is [partial hydration](https://docs.astro.build/en/concepts/islands/), adapted for Shopify. Where Astro uses its own compiler and supports multiple frameworks, Kona uses Liquid for server rendering, [Web Components](https://developer.mozilla.org/en-US/docs/Web/API/Web_components) for client interactivity, and [`vite-plugin-shopify-theme-islands`](https://github.com/Rees1993/vite-plugin-shopify-theme-islands) by Alex Rees for hydration orchestration. The plugin provides the revive runtime, the `client:*` directive syntax (which mirrors [Astro's API](https://docs.astro.build/en/reference/directives-reference/#client-directives)), and the dynamic import machinery that ties it all together.

## How revive works

The hydration runtime is imported in the main entry point:

```js
// theme/frontend/entrypoints/theme.js
import 'vite-plugin-shopify-theme-islands/revive'
```

At build time the plugin walks `theme/frontend/islands/`, statically reads each file's `customElements.define("tag", ...)` call (the default `tagSource: "registeredTag"` mode), and emits a virtual module that maps each tag to a lazy `import()` of its file. Duplicate tags fail compilation; a file with no static `customElements.define(...)` also fails. The filename is convention only — the registered tag inside the file is what owns the lazy-load boundary.

At runtime:

1. **Scans the DOM** for any custom element whose tag appears in the build-time map.
2. **Reads directives** — each element's `client:*` attributes (`client:visible`, `client:media`, `client:idle`, `client:defer`, `client:interaction`, plus any registered custom directives) are chained in canonical order.
3. **Waits for each gate to resolve** — gates run sequentially with AND semantics. A `client:visible client:interaction` element only attaches its interaction listeners after entering the viewport.
4. **Dynamically imports** the island module, which calls `customElements.define()`. The browser upgrades the element in place and fires `connectedCallback`.

```mermaid
sequenceDiagram
    participant HTML as Server HTML
    participant Revive as Revive Runtime
    participant API as Browser API
    participant Island as Island Module

    HTML->>Revive: DOM contains <cart-drawer client:idle>
    Revive->>API: requestIdleCallback()
    API-->>Revive: Idle callback fires
    Revive->>Island: import('./islands/cart-drawer.js')
    Island->>Island: customElements.define('cart-drawer', CartDrawer)
    Note over Island: Browser upgrades element,<br/>connectedCallback fires
    Island-->>Revive: islands:load event dispatched
```

## Dynamic content and nested islands

Revive uses a [`MutationObserver`](https://developer.mozilla.org/en-US/docs/Web/API/MutationObserver) to watch for custom elements added after initial page load. This handles section rendering in the theme editor, AJAX content (cart updates, search results), and nested islands.

Islands can contain other islands. A child island nested inside an unloaded parent is held until the parent's module resolves; the runtime then re-walks the parent's subtree and the child activates with its own directives intact. No manual registration is needed.

For partial DOM swaps (drawers, modals, AJAX content replacement) the `/revive` module also exports `scan(container)`, `observe(container)`, `unobserve(container)`, and `disconnect()` helpers for explicit subtree control.

By default, failed island loads are not retried — a single dynamic-import failure dequeues the island. Opt into automatic retry with exponential backoff via the plugin's `retry: { retries, delay }` option, and use `directiveTimeout` to abandon islands whose custom directives never call `load()`.

## Runtime events

Revive dispatches events on `document` for monitoring:

**`islands:load`** — Fired when an island hydrates successfully.

```js
document.addEventListener('islands:load', (event) => {
  const { tag, duration, attempt } = event.detail
  console.log(`${tag} hydrated in ${duration}ms (attempt ${attempt})`)
})
```

**`islands:error`** — Fired when an island load fails, a custom directive throws, or `directiveTimeout` expires. Fires on every retry attempt, not only the final failure. The detail includes `tag`, `error`, and `attempt`.

```js
document.addEventListener('islands:error', (event) => {
  console.error(`Failed to load island: ${event.detail.tag}`, event.detail.error)
})
```

For typed listeners, import the helpers from the `/events` entry:

```js
import { onIslandLoad, onIslandError } from 'vite-plugin-shopify-theme-islands/events'

const offLoad = onIslandLoad(({ tag, duration, attempt }) => {
  analytics.track('island_loaded', { tag, duration, attempt })
})
const offError = onIslandError(({ tag, error, attempt }) => {
  errorReporter.capture(error, { context: tag, attempt })
})
```

## Progressive enhancement

Because Liquid renders complete HTML, every component works before JavaScript loads. Islands _enhance_ the base experience:

| Component | Without JS | With JS |
|-----------|-----------|---------|
| Header drawer | `<details>`/`<summary>` toggles natively | Smooth animation, focus trap, overlay |
| Variant picker | Radio buttons submit the form | Updates price and URL without reload |
| Cart form | Standard form submits to `/cart` | AJAX add-to-cart, drawer opens with live update |
| Sticky header | Static header at top | Hides on scroll down, reveals on scroll up |

The HTML _is_ the product. JavaScript adds refinements.

## Anatomy of an island

### Liquid snippet

```liquid
<sticky-header client:idle>
  <header id="shopify-section-header">
    <!-- Full header markup rendered by Liquid -->
  </header>
</sticky-header>
```

### Island JavaScript

```js
// theme/frontend/islands/sticky-header.js

class StickyHeader extends window.HTMLElement {
  connectedCallback() {
    this.controller = new AbortController()
    this.header = document.getElementById('shopify-section-header')
    this.headerBounds = {}

    window.addEventListener('scroll', this.onScroll.bind(this), {
      signal: this.controller.signal
    })

    this.createObserver()
  }

  disconnectedCallback() {
    this.controller?.abort()
  }

  createObserver() {
    const observer = new IntersectionObserver((entries, observer) => {
      this.headerBounds = entries[0].intersectionRect
      observer.disconnect()
    })
    observer.observe(this.header)
  }

  onScroll() {
    // Show/hide header based on scroll direction
  }
}

window.customElements.define('sticky-header', StickyHeader)
```

Key patterns:

- **`connectedCallback`** sets up event listeners with `AbortController` for cleanup
- **`disconnectedCallback`** calls `this.controller.abort()` to remove all listeners
- **`customElements.define`** at the bottom registers the element — called once on import, the browser upgrades all matching elements
- **No constructor DOM access** — DOM queries happen in `connectedCallback`, not the constructor

## Naming convention

Tag ownership is read from the static `customElements.define("tag", ...)` call in each island file — the filename is not what binds the tag. Kona's convention is to keep them in sync (`cart-drawer.js` → `<cart-drawer>`) so the file is easy to find from the tag.

| File | `customElements.define(...)` | Tag |
|------|------------------------------|-----|
| `cart-drawer.js` | `customElements.define('cart-drawer', ...)` | `<cart-drawer>` |
| `product-form.js` | `customElements.define('product-form', ...)` | `<product-form>` |
| `sticky-header.js` | `customElements.define('sticky-header', ...)` | `<sticky-header>` |

The plugin requires **exactly one** static `customElements.define(...)` per island file. Custom element names [must contain a hyphen](https://developer.mozilla.org/en-US/docs/Web/API/CustomElementRegistry/define) — this is a web platform requirement. Two files registering the same tag is a compile-time error; rename one or use `resolveTag()` to remap.

## Component inheritance

Some islands share behavior through class inheritance. `DetailsModal` is a base class providing open/close, focus trap, and overlay behavior:

```
details-modal.js (base class)
  ├── header-drawer.js
  └── password-modal.js
```

## Next steps

- [Hydration Directives](./hydration-directives) — Choose when each island loads
- [Creating Islands](/assets/creating-islands) — Build your first island step by step
