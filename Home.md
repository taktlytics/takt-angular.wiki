# @vskstudio/takt-angular

Idiomatic Angular wrapper for [Takt](https://github.com/vskstudio/takt-core), privacy-friendly analytics. Standalone APIs for Angular 17+.

## Install

```bash
pnpm add @vskstudio/takt-angular @vskstudio/takt-core
```

## Setup

Register Takt once at bootstrap with `provideTakt`. It boots only in the browser, fires the initial pageview, wires up the requested autocapture, and disposes everything when the app is destroyed.

```ts
import { bootstrapApplication } from '@angular/platform-browser'
import { provideTakt } from '@vskstudio/takt-angular'
import { AppComponent } from './app/app.component'

bootstrapApplication(AppComponent, {
  providers: [
    provideTakt({
      // domain defaults to location.hostname, endpoint to /api/event
      outbound: true, // auto-track outbound links
      files: true, // auto-track downloads (or pass ['pdf', 'zip'])
      // spa: true, respectDnt: true, excludeLocalhost: true (defaults)
    }),
  ],
})
```

SSR-safe: on the server `provideTakt` is inert and `TaktService` no-ops.

## Track events imperatively

Inject `TaktService` anywhere. Every method is a never-throwing no-op on the server, and before init except consent: `optOut()`, `optIn()` and `isOptedOut()` go straight to the stored choice, so a consent banner works before `provideTakt` has booted.

```ts
import { Component, inject } from '@angular/core'
import { TaktService } from '@vskstudio/takt-angular'

@Component({ /* ... */ })
export class CheckoutComponent {
  private readonly takt = inject(TaktService)

  buy() {
    this.takt.track('Purchase', {
      props: { plan: 'pro' },
      revenue: { amount: '29.00', currency: 'EUR' },
    })
  }

  // takt.pageview(), takt.optOut(), takt.optIn() are also available.
}
```

## Track clicks declaratively

The `taktEvent` directive resolves the live instance at click time.

```ts
import { TaktEventDirective } from '@vskstudio/takt-angular'

@Component({
  standalone: true,
  imports: [TaktEventDirective],
  template: `
    <button
      taktEvent="Signup"
      [taktProps]="{ plan: 'pro' }"
      [taktRevenue]="{ amount: '29.00', currency: 'EUR' }"
    >
      Sign up
    </button>
  `,
})
export class SignupComponent {}
```

## Widgets

Standalone, server-rendered widget components. The badge is an `<img>` (SVG); the embed is a sandboxed `<iframe>` (`sandbox="allow-scripts allow-same-origin"`, `referrerpolicy="strict-origin-when-cross-origin"`). Both lazy-load.

```ts
import { TaktBadgeComponent, TaktEmbedComponent } from '@vskstudio/takt-angular'

@Component({
  standalone: true,
  imports: [TaktBadgeComponent, TaktEmbedComponent],
  template: `
    <takt-badge domain="example.com" variant="d" glyph="dash" lang="fr" alt="Visits" />
    <takt-embed domain="example.com" theme="dark" [width]="404" [height]="264" />
  `,
})
export class StatsComponent {}
```

**`<takt-badge>`** inputs: `domain` (required), `variant` (`'a' | 'b' | 'd'`), `glyph` (`'unplug' | 'dash' | 'off' | 'eyeoff'`), `lang` (`'fr' | 'en'`), `host`, and `alt` — an overridable label that defaults to `"takt"`.

**`<takt-embed>`** inputs: `domain` (required), `theme` (`'light' | 'dark' | 'auto'`), `lang`, `host`, `width` (404), `height` (264), `title` (`"takt"`).

The optional `host` input must be an absolute `http(s)` URL — core validates it (throwing on anything else, e.g. a `javascript:` URL) and reduces a valid host to its origin (dropping any path or query). An empty `host` targets the same origin. The embed `src` is built by core's trusted URL builder and only then passed through `bypassSecurityTrustResourceUrl`, so the sanitizer bypass only ever trusts a scheme-checked URL.

Read public stats programmatically with `createStats`:

```ts
import { createStats } from '@vskstudio/takt-angular'

const stats = createStats({ domain: 'example.com' })
const summary = await stats.summary({ period: '7d' })
const series = await stats.timeseries({ period: '30d' })
```

## Framework-agnostic custom element

For non-Angular pages (or a plain `<script>` tag), use the self-contained `<takt-analytics>` element. Privacy attributes are on by default; set them to `false` to disable.

```ts
import { defineTaktElement } from '@vskstudio/takt-angular/element'
defineTaktElement() // also auto-runs on import
```

```html
<takt-analytics domain="example.com" outbound files></takt-analytics>
```

Add a `debug` attribute to log each payload; `debug="false"` or `"0"` turns it off.

Via CDN (bundles core, no build step):

```html
<script type="module" src="https://unpkg.com/@vskstudio/takt-angular/dist/element/index.js"></script>
<takt-analytics></takt-analytics>
```

## API

| Export | Description |
| --- | --- |
| `provideTakt(config?)` | `EnvironmentProviders` — install at bootstrap. |
| `TaktService` | Injectable: `track`, `pageview`, `optOut`, `optIn`, `isOptedOut`, `instance`. |
| `TaktEventDirective` | `[taktEvent]` standalone directive for click tracking. |
| `TaktBadgeComponent` | `<takt-badge>` standalone component — server-rendered SVG badge. |
| `TaktEmbedComponent` | `<takt-embed>` standalone component — sandboxed server-rendered iframe. |
| `createStats(opts?)` | Public stats client (`summary`/`timeseries`/`realtime`/`breakdown`). |
| `optOut`, `optIn`, `isOptedOut` | Consent functions re-exported from core, usable without any instance. |
| `TAKT_CONFIG` | InjectionToken holding the resolved config. |
| `defineTaktElement` | Registers `<takt-analytics>` (from `./element`). |

### `TaktConfig`

`domain?`, `endpoint?`, `outbound = false`, `files = false` (or `string[]`), `spa = true`, `respectDnt = true`, `excludeLocalhost = true`, `exclude = []` (path prefixes never tracked, e.g. `['/app', '/account']`, segment-bounded, checked at send time), `scrubUrl?` (transforms the page URL, the referrer, and the `url` prop of outbound-link and file-download events), `debug = false` (logs each payload with `console.debug` before sending).

## License

MIT © VSK Studio

---

### Links
- **Repository**: [github.com/vskstudio/takt-angular](https://github.com/vskstudio/takt-angular)
- **npm**: [`@vskstudio/takt-angular`](https://www.npmjs.com/package/@vskstudio/takt-angular)
- **Core**: [takt-core](https://github.com/vskstudio/takt-core) · [its wiki](https://github.com/vskstudio/takt-core/wiki)
