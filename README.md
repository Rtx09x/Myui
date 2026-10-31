# My UI

A standalone collection of React visual primitives: buttons, switches, sliders,
menus, context menus, dialogs, inputs, settings controls, tooltips, breadcrumbs,
shortcut caps, notifications, animated text, and 140 static SVG glyphs.

The gallery also demonstrates sidebar rows, message bubbles, a project rail, and
a composer surface. Examples use local, disposable state. No server is required.

## Run the gallery

Requires Node.js 22.12+ (or a compatible newer release).

```sh
npm ci
npm run dev
```

```sh
npm run typecheck
npm run build
npm test
```

Browser tests use Playwright Chromium. Install it with
`npx playwright install chromium`, or set `PLAYWRIGHT_CHROMIUM_EXECUTABLE_PATH`
to an existing Chromium binary. `npm run preview` serves the production gallery.

## Use the primitives

This repository is a source package named `@my-ui/primitives`; it is not published
to npm. Add it as a local/workspace dependency in a React 19 project, and install
the dependencies listed in `package.json`. The consumer compiles the TypeScript.

```tsx
import {SettingsGroup, SettingsRow, Switch} from "@my-ui/primitives";

export function Preferences({enabled, onChange}: {
  enabled: boolean;
  onChange: (enabled: boolean) => void;
}) {
  return (
    <SettingsGroup title="Preferences">
      <SettingsRow title="Notifications" control={
        <Switch aria-label="Notifications" checked={enabled} onCheckedChange={onChange} />
      } />
    </SettingsGroup>
  );
}
```

The stylesheet expects Tailwind CSS 4, the corner-shape plugin, and the shadcn
animation utilities. Use `gallery/styles.css` and `vite.config.ts` as a working
host example:

```css
@import "tailwindcss";
@import "shadcn/tailwind.css";
@import "@my-ui/primitives/appearance.css";
@import "@my-ui/primitives/styles.css";
@plugin "@toolwind/corner-shape";
```

Set `data-ui="catalyst"` on the document root to enable the preserved surface
styles. This is a CSS styling namespace. Set `data-theme` to the selected palette
and `data-color-mode` to `dark` or `light`. Apply resolved semantic colors:

```ts
import {getAppTheme, resolveTheme} from "@my-ui/primitives";
import {materialSurfaceColors} from "@my-ui/primitives/themes/foundation";

const colors = {...resolveTheme(getAppTheme("material").dark), ...materialSurfaceColors};
for (const [key, color] of Object.entries(colors)) {
  document.documentElement.style.setProperty(`--theme-${key}`, color);
}
```

Apply the Material overrides only for Material in dark mode. Other palettes and
light mode use `resolveTheme` directly. Theme application is shown in
`gallery/main.tsx`; the controls receive values and callbacks from their host.

`ComposerSurface`, `MessageBubble`, and `SidebarRow` are available from
`@my-ui/primitives/patterns`. `ToastStack` supplies presentation; consumers can
trigger notices using `sonner`. Subpath imports such as
`@my-ui/primitives/button` also work.

## Visual foundations

See [DESIGN.md](DESIGN.md) for palettes, typography, geometry, gradients, elevation,
and motion. The library targets modern browsers supporting relative colors,
`color-mix`, and backdrop blur. Corner-shape gracefully falls back to rounding.

## Scope and notices

Only presentation code, styling, theme color calculations, static glyphs, and
demonstration interactions are included. Application services, execution logic,
transport, persistence, credentials, private documents, and source history are
excluded. Icon source archives and original filesystem metadata are excluded.

Third-party notices are in [NOTICE.md](NOTICE.md). No blanket open-source license
is granted by this repository; public visibility alone does not grant a license.
