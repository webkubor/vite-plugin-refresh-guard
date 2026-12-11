<h1 align="center">vite-plugin-refresh-guard</h1>

<p align="center"><a href="README.md">简体中文</a> / <strong>English</strong></p>

<p align="center">Silent refresh, toast-then-refresh, or blocking modal: decide what happens after a deploy in one line of Vite config.</p>

<p align="center">
  <a href="https://www.npmjs.com/package/vite-plugin-refresh-guard"><img alt="npm version" src="https://img.shields.io/npm/v/vite-plugin-refresh-guard?style=flat"></a>
  <a href="https://www.npmjs.com/package/vite-plugin-refresh-guard"><img alt="npm downloads" src="https://img.shields.io/npm/dm/vite-plugin-refresh-guard?style=flat"></a>
  <a href="https://github.com/webkubor/vite-plugin-refresh-guard/actions/workflows/ci.yml?query=branch%3Amain"><img alt="CI status on main" src="https://img.shields.io/github/actions/workflow/status/webkubor/vite-plugin-refresh-guard/ci.yml?branch=main&style=flat&label=CI"></a>
  <a href="LICENSE"><img alt="license" src="https://img.shields.io/github/license/webkubor/vite-plugin-refresh-guard?style=flat"></a>
</p>

<p align="center">
  <strong><a href="#install">Install</a></strong> · <a href="#quick-start">Quick start</a> · <a href="LICENSE">MIT License</a>
</p>

<p align="center">
  <img src="https://cdn.jsdelivr.net/gh/webkubor/free-imgbed@main/projects/vite-plugin-refresh-guard/shot-update-modal.png" width="720" alt="A page still on v1.3.2 after v1.4.0 was deployed: modal-blocking mode shows the update dialog with what changed">
</p>

## Why This

Configurable "there's a new version, here's what happens next" for Vite apps.

Most projects that solve this end up with one of three answers, usually picked by accident and
never revisited:

- **Silent** — just refresh in the background, the user never notices.
- **Toast, then auto-refresh** — a small non-blocking notice, then refresh after a short delay.
- **Blocking modal** — stop the user, make them click "update now" before they can continue.

This package makes that an explicit, per-project choice instead of copy-pasted glue code that
drifts every time someone touches it. Framework-agnostic core, thin Vue and React adapters.

## Install

```bash
npm i -D vite-plugin-refresh-guard
```

`vue`, `react`/`react-dom`, and `vite` are peer dependencies — install whichever you actually use (vite >=4 <10, vue >=3, react >=18).

## Minimal example

Just want users to land on the new code after a deploy, with no UI at all? Three files are enough (Vue shown):

```ts
// vite.config.ts
import { defineConfig } from 'vite'
import vue from '@vitejs/plugin-vue'
import { refreshGuard } from 'vite-plugin-refresh-guard'

export default defineConfig({
  plugins: [vue(), refreshGuard()],
})
```

```ts
// env.d.ts
/// <reference types="vite-plugin-refresh-guard/client" />
```

```vue
<!-- App.vue -->
<script setup lang="ts">
import { useVersionCheck } from 'vite-plugin-refresh-guard/vue'

useVersionCheck(__REFRESH_GUARD_VERSION__, { mode: 'silent' })
</script>
```

In `silent` mode a detected update reloads the page directly, so no component needs to be mounted. React works the same way: call `useVersionCheck(__REFRESH_GUARD_VERSION__, { mode: 'silent' })` from `vite-plugin-refresh-guard/react` in your root component.

`version.json` is only emitted by `vite build`, so verify against the build output with `vite preview` or any static server. For a toast or a modal, read on to Quick start.

## Quick start

**`vite.config.ts`**

```ts
import { defineConfig } from 'vite'
import { refreshGuard } from 'vite-plugin-refresh-guard'

export default defineConfig({
  plugins: [refreshGuard()],
})
```

This does two things at build time:
1. Writes `version.json` into your build output (`{ version, buildId, commit, time }`).
2. Bakes the current version into your bundle as a global, `__REFRESH_GUARD_VERSION__`.

**Vue**

```vue
<script setup lang="ts">
import { useVersionCheck } from 'vite-plugin-refresh-guard/vue'
import UpdatePrompt from 'vite-plugin-refresh-guard/vue/UpdatePrompt.vue'
import { latestContent } from 'virtual:refresh-guard-changelog'
// import { isDark } from './your-theme-state' — pass this too if your site has a theme toggle

const { hasUpdate, latestInfo, applyUpdate, mode } = useVersionCheck(__REFRESH_GUARD_VERSION__, {
  mode: 'toast-auto', // 'silent' | 'toast-auto' | 'modal-blocking'
})
</script>

<template>
  <UpdatePrompt
    :visible="hasUpdate" :mode="mode" :version="latestInfo?.version"
    :changelog-html="latestContent"
    @refresh="applyUpdate"
  />
</template>
```

> Don't skip `:changelog-html` — without it, the `modal-blocking` prompt only shows a git hash and
> the user has no idea what actually changed. If your site has a dark mode, pass your theme state
> to `:dark` (e.g. `:dark="isDark"`) so the modal follows your site's own theme — otherwise it only
> follows the visitor's OS dark-mode setting, which can look broken (a light site with a dark modal).

**React**

```tsx
import { useVersionCheck } from 'vite-plugin-refresh-guard/react'
import { UpdatePrompt } from 'vite-plugin-refresh-guard/react/UpdatePrompt'
// import { latestContent } from 'virtual:refresh-guard-changelog' — wire this up however your React setup handles virtual modules

function App() {
  const { hasUpdate, latestInfo, applyUpdate, mode } = useVersionCheck(__REFRESH_GUARD_VERSION__, {
    mode: 'modal-blocking',
  })
  return (
    <UpdatePrompt
      visible={hasUpdate} mode={mode} version={latestInfo?.version}
      changelogHtml={latestContent}
      dark={isDarkMode /* pass your own theme state; omitting it always renders light */}
      onRefresh={applyUpdate}
    />
  )
}
}
```

Add `/// <reference types="vite-plugin-refresh-guard/client" />` to your `env.d.ts` (or wherever
your other `vite/client` reference lives) so TypeScript knows about `__REFRESH_GUARD_VERSION__`.

Don't want the prebuilt UI? Use `useVersionCheck`'s `hasUpdate`/`latestInfo`/`applyUpdate` and
render your own — the components are a starting point, not a requirement.

## Picking a mode

| Mode | User sees | When to use it |
|---|---|---|
| `silent` | Nothing. Refreshes in the background. | Internal tools, dashboards nobody's mid-task in. Pairs well with `vite-plugin-pwa`'s own `registerType: 'autoUpdate'` doing the same job at the service-worker level — you may not need this package's polling at all in that case, just wire `notifyExternalUpdate()` (see below) if you want changelog display too. |
| `toast-auto` (default) | A small corner notice, then refresh after `autoRefreshDelay` (default 1.2s). | Most consumer-facing apps. Gives the user a beat to notice, doesn't block them. |
| `modal-blocking` | A centered, non-dismissible prompt. Refresh only on click. | Apps where refreshing mid-task loses real work (a half-filled form, an in-progress upload), or where you want confirmation before applying (matches what we found in ModelGo's console app). |

You're not locked into version.json polling only — `checker.notifyExternalUpdate(info)` (also
exposed by both adapters) feeds an update signal from anywhere else into the same mode logic,
most usefully from `vite-plugin-pwa`'s `registerSW({ onNeedRefresh })` callback if you're also
running a service worker and want its update event to drive the same toast/modal instead of
(or in addition to) polling.

## Options

```ts
interface VersionCheckerOptions {
  versionUrl?: string          // default '/version.json'
  buildId?: string             // this build's deployment id; defaults to the plugin-injected __REFRESH_GUARD_BUILD_ID__. See below
  interval?: number            // default 5 minutes; 0 disables polling
  checkOnVisible?: boolean     // re-check on tab focus, default true
  mode?: 'silent' | 'toast-auto' | 'modal-blocking' // default 'toast-auto'
  autoRefreshDelay?: number    // toast-auto only, default 1200ms
  refreshCooldown?: number     // min ms between forced refreshes, default 90s — guards against reload loops
  guardChunkErrors?: boolean   // force-refresh once on a stale-chunk load failure, default true
  changelog?: string | boolean | { mode?: 'bake' | 'fetch', url?: string } // runtime changelog options
  onUpdateAvailable?: (info) => void | boolean // return false to take over the UI yourself
  onBeforeRefresh?: () => void // flush analytics etc. right before location.reload()
}
```

**The comparison key is `buildId`, not `version`.** They answer different questions: `version` says "which release is this", `buildId` says "is the hashed JS/CSS I'm running still the set being served". Two deploys that never bumped package.json — and rollbacks — are visible only to the build id. A version compare misses them silently, and silent is exactly the failure nobody reports.

`buildId` defaults to the git short SHA at build time (timestamp fallback without git) and is injected by the plugin's `define` into both the bundle and `version.json`, so you never pass it by hand. Pass it explicitly only when constructing `UpdateChecker` yourself or aligning ids across builds; an empty string opts back into version comparison.

Plugin options (`refreshGuard({ ... })`):

```ts
interface RefreshGuardPluginOptions {
  version?: string        // default: read from package.json
  buildId?: string        // deployment identity, default: git short SHA; pass your own for monorepos / no-git
  includeCommit?: boolean // default true; silently omitted outside a git repo
  outFile?: string        // default 'version.json'
  changelog?: string | false | {
    mode?: 'bake' | 'fetch' // 'bake' bakes into virtual module (default); 'fetch' copies to dist for runtime fetch
    file?: string           // local changelog file path, default 'CHANGELOG.md'
    outFile?: string        // output filename in dist, default 'CHANGELOG.md'
    url?: string            // runtime fetch URL, default '/CHANGELOG.md'
  }
}
```

### `buildId`: what the client is actually comparing

The runtime compares `buildId`, not `version`, because it answers "is the build I'm running still the one being served?".

| Situation | Default | What you may need to do |
|---|---|---|
| Single app, single repo | git short SHA | Nothing |
| Monorepo deploying **only changed apps** (`turbo --filter`) | git short SHA | Nothing — app B's `version.json` isn't rewritten when only A ships |
| Monorepo doing a **full rebuild + full deploy** | git short SHA | Pass an app-scoped id: `buildId: \`${commit}-${process.env.APP_NAME}\`` |
| Tarball / Docker image with no `.git` | falls back to `version` | Pass the CI build number: `buildId: process.env.CI_BUILD_ID` |
| `includeCommit: false` | falls back to `version` | Same — not precise, but **stable** |

Two edges worth knowing:

- **It may over-report when bytes are identical but the commit moved.** A commit is repo-wide, coarser than the artifact. One extra reload beats running stale code forever.
- **The fallback is never a timestamp.** A timestamp differs on every build, so every deploy would prompt a reload — that turns a detector into a false alarm users learn to ignore.

## Changelog Display (Full export and Runtime fetch)

```ts
import { latestVersion, latestContent, allVersions } from 'virtual:refresh-guard-changelog'
```

- **Latest & Full History**: `latestVersion` and `latestContent` provide the newest version title and markdown body; `allVersions: Array<{ version, date, content }>` parses all historical version sections, enabling in-app changelog centers without custom backend APIs.
- **Runtime Fetch Mode**: Configure `refreshGuard({ changelog: { mode: 'fetch' } })` to emit `dist/CHANGELOG.md` at build time. The client can automatically fetch and parse updates at runtime (`useVersionCheck` exposes `changelog` and `fetchChangelog()`).
- **Bullet Extraction Utility**: `extractBulletPoints(markdown)` automatically extracts list items from markdown text.

## Feature Notification Card (UpdateCard)

Need a rich feature notification card instead of a plain toast notice? Drop in `UpdateCard`:

- **Auto Bullet Extraction**: Automatically parses list items (`- `, `* `, `1. `) from Markdown content into clean bullet points.
- **Dual Layout**: `layout="floating"` for a smooth slide-in bottom-right notification card, or `layout="inline"` to embed in a dashboard/header.
- **Interactive**: Version badge, release date, max item truncation (with "+N more improvements"), one-click refresh button, and "view full changelog" link.

**Vue**

```vue
<script setup lang="ts">
import { useVersionCheck } from 'vite-plugin-refresh-guard/vue'
import UpdateCard from 'vite-plugin-refresh-guard/vue/UpdateCard.vue'
import { latestContent, latestVersion } from 'virtual:refresh-guard-changelog'

const { hasUpdate, latestInfo, applyUpdate } = useVersionCheck(__REFRESH_GUARD_VERSION__)
</script>

<template>
  <UpdateCard
    :visible="hasUpdate"
    :version="latestInfo?.version || latestVersion"
    :content="latestContent"
    view-more-url="/#/changelog"
    @refresh="applyUpdate"
  />
</template>
```

**React**

```tsx
import { useVersionCheck } from 'vite-plugin-refresh-guard/react'
import { UpdateCard } from 'vite-plugin-refresh-guard/react/UpdateCard'
import { latestContent } from 'virtual:refresh-guard-changelog'

function App() {
  const { hasUpdate, latestInfo, applyUpdate } = useVersionCheck(__REFRESH_GUARD_VERSION__)
  return (
    <UpdateCard
      visible={hasUpdate}
      version={latestInfo?.version}
      content={latestContent}
      viewMoreUrl="/#/changelog"
      onRefresh={applyUpdate}
    />
  )
}
```

## Styling

`UpdatePrompt` ships with a generic blue-on-white look and doesn't assume your brand colors. Every color/radius reads a `--rg-*` CSS custom property first, falling back to a default — set these anywhere in your own global styles (`:root` or any ancestor) to make the modal match your product without touching the package source:

```css
:root {
  --rg-accent: var(--brand);        /* primary button color, default #2563eb */
  --rg-accent-fg: #fff;             /* primary button text color */
  --rg-radius: 16px;                /* modal/toast corner radius */
  --rg-modal-bg: #fff;              /* modal background (light) */
  --rg-modal-fg: #111827;           /* modal text (light) */
  --rg-modal-bg-dark: #1f2937;      /* modal background (dark, paired with :dark or OS dark mode) */
  --rg-modal-fg-dark: #f3f4f6;
  --rg-body-fg: #4b5563;            /* body text color */
  --rg-body-fg-dark: #d1d5db;
  --rg-overlay-bg: rgba(15, 15, 20, 0.55); /* backdrop behind the modal */
  --rg-toast-bg: #1f2937;           /* toast-auto mode's notice bar */
  --rg-toast-fg: #fff;
}
```

You don't need to set all of them — override just `--rg-accent` for a quick brand match and leave the rest at their defaults.

## Why not just service workers?

`vite-plugin-pwa`'s `autoUpdate` mode is a perfectly good `silent` implementation if you're
already running a service worker — this package doesn't replace that. What it adds is: a
uniform way to also get a `toast-auto` or `modal-blocking` experience (which a bare service
worker can't give you a clean hook for without writing this exact plumbing yourself), a
non-PWA `version.json`-polling fallback for apps that don't want a service worker at all, and
the changelog-display layer. Use whichever pieces you need; they're independent.

## License

MIT
