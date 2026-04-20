# How To Make a Vaadin 8 Application a PWA

Vaadin 8 was released before Progressive Web Apps became a standard checkbox in Java web frameworks. Still, adding core PWA behavior is very doable.

This guide shows a practical, low-friction way to add PWA support to a Vaadin 8 app, based on the implementation in this repository.

In newer Vaadin generations (Flow-based Vaadin 10+ and especially current versions), PWA support is built in and much more automatic. But as this Vaadin 8 example shows, doing it manually is not a daunting task.

## Why bother with PWA in Vaadin 8?

PWA gives you real user-facing wins even for server-side apps:

- Better resilience on flaky networks.
- Installable app feel on mobile and desktop.
- Faster recovery after connectivity drops.
- Branded offline experience instead of a browser error page.

For line-of-business apps, the most valuable part is usually not "offline-first data editing", but graceful handling of temporary outages.

## Important limitation: Vaadin 8 is stateful

Vaadin 8 UIs are server-driven and stateful. That has consequences:

- The UI state lives on the server session.
- Client-side offline mode cannot continue normal interaction with server-backed views.
- You cannot make full Vaadin 8 CRUD screens truly offline without a larger client-side architecture.

So for Vaadin 8, a realistic PWA target is:

- Keep app installability and branding.
- Provide a clear offline fallback page.
- Return users safely to the app when connectivity comes back.

This is exactly what this project implements.

## Architecture at a glance

The implementation is split into five pieces:

1. `manifest.webmanifest` for installability metadata.
2. `sw.js` service worker for offline shell caching and navigation fallback.
3. `offline.html` as the actual offline UI.
4. Bootstrap hook in `Servlet` to register SW and handle online/offline redirects.
5. `PwaResourcesServlet` to serve PWA assets with correct content types.

Optional but recommended: allowlist these routes in request filtering (`/sw.js`, `/manifest.webmanifest`, `/offline.html`, `/icons/*`).

![PWA online offline state flow](images/diagrams/svg/pwa-online-offline-state-flow.svg)

*Figure: Core PWA assets and runtime transition flow from online state to offline fallback and back to restored route.*

## Step 1: Add a web manifest

Create `manifest.webmanifest` under your web resources and include app name, colors, scope, and icons.

Minimal example:

```json
{
  "name": "Vaadin Create 23",
  "short_name": "VaadinCreate",
  "start_url": "/",
  "scope": "/",
  "display": "standalone",
  "theme_color": "#0b5fff",
  "icons": [
    { "src": "/icons/icon-192.png", "sizes": "192x192", "type": "image/png" }
  ]
}
```

## Step 2: Add a service worker for navigation fallback

In `sw.js`, cache an offline shell and intercept navigation requests.

Minimal pattern:

```javascript
self.addEventListener("fetch", (event) => {
  if (event.request.mode !== "navigate") {
    return;
  }

  event.respondWith(
    fetch(event.request).catch(() => caches.match("/offline.html"))
  );
});
```

In this project, the worker also:

- Uses a versioned cache name (`vaadincreate-offline-v2`).
- Pre-caches CSS and brand image used by `offline.html`.
- Cleans old caches during `activate`.
- Marks SW responses no-cache server-side for faster updates.

## Step 3: Build an offline page that feels like your app

Create an `offline.html` that matches the app visual language.

Keep it simple:

- Explain that interactive views are unavailable offline.
- Show status text.
- Tell users they will be redirected when online.

In this project, `offline.html` also includes:

- Menu/topbar shell styling aligned with the Vaadin theme.
- Localized text (`en`, `fi`, `sv`, `de`) based on language cookie.
- Online polling fallback and keyboard-accessible "return" chip.

## Step 4: Register SW and control redirect flow from bootstrap

In Vaadin 8, a clean place to inject this is a `BootstrapListener` in your servlet.

Core idea:

- Add manifest and icon tags in `head`.
- Register service worker on page load.
- On `offline`, store current URL in `sessionStorage` and redirect to `/offline.html`.
- On `online`, if currently on offline page, redirect back to stored URL.

Minimal snippet:

```javascript
var returnUrlKey = "pwa-return-url";
window.addEventListener("offline", function () {
  sessionStorage.setItem(returnUrlKey, window.location.href);
  window.location.href = "/offline.html";
});
```

The production implementation should include safety checks to avoid redirect loops (for example if stored URL itself is `/offline.html`).

## Step 5: Serve PWA assets explicitly

Add a dedicated servlet for static PWA assets, for example:

- `/sw.js`
- `/manifest.webmanifest`
- `/offline.html`
- `/icons/*`

Why this helps:

- Explicit MIME types avoid browser surprises.
- Easier cache header control for service worker.
- Cleaner separation from Vaadin request handling.

Minimal content type mapping idea:

```java
if (path.endsWith(".webmanifest")) return "application/manifest+json";
if (path.endsWith(".js")) return "application/javascript";
if (path.endsWith(".html")) return "text/html;charset=UTF-8";
```

## Step 6: Make sure request filtering allows PWA endpoints

If your app has a strict URL filter or security gate, include PWA endpoints in allowlist logic.

Otherwise the browser can fail to fetch `sw.js` or `offline.html`, and the whole PWA flow breaks.

## Practical testing checklist

Run through these after implementation:

1. Open app online, verify manifest and SW registration in browser devtools.
2. Simulate offline network, navigate or reload, confirm offline page appears.
3. Restore online network, confirm redirect back to previous route (or root fallback).
4. Verify offline page assets are available from cache.
5. Verify locale-specific copy if you localize offline page text.

## Benefits and trade-offs summary

What you get in Vaadin 8:

- Installable app metadata.
- Branded fallback offline UX.
- Better perceived reliability on unstable networks.

What you do not get automatically:

- Full offline interaction with server-backed Vaadin views.
- Seamless local data sync for regular Vaadin 8 forms/grids.

That trade-off is expected for a stateful server UI framework.

## Vaadin 8 DIY vs newer Vaadin built-in PWA

In modern Vaadin versions, PWA support is largely built in and configured declaratively. You get automation and no boilerplate with one annotation.

In Vaadin 8, you build these pieces yourself. The upside is full control, and the amount of code is still very manageable, especially if your goal is robust offline fallback rather than full offline business workflows.

If you are maintaining Vaadin 8 in production, this pattern is a pragmatic way to improve UX and resilience without a major rewrite.
