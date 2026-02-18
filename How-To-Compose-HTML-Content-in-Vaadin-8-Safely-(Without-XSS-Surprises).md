# How To Compose HTML Content in Vaadin 8 Safely (Without XSS Surprises)

Vaadin 8 makes it easy to show text safely: **all component APIs escape text by default**.

But the moment you opt into HTML rendering (for example with `ContentMode.HTML`), the safety contract changes:

- Vaadin will render your string as markup
- The browser will interpret it as DOM
- And it becomes **your responsibility** to prevent XSS

This tutorial shows a practical, low-friction approach that this codebase already uses: a tiny `Html` builder that **escapes text**, provides an **HTML abstraction**, and **sanitizes** the final markup.

---

## Step 0: Know where the danger starts

These are common Vaadin 8 “HTML entry points”:

- `new Label(htmlString, ContentMode.HTML)`
- `label.setContentMode(ContentMode.HTML)` then `label.setValue(htmlString)`
- `component.setDescription(htmlString, ContentMode.HTML)` (tooltips/hover popups)
- `grid.setDescriptionGenerator(generator, ContentMode.HTML)`

In this repository you can find examples of all of these.

Rule of thumb:

- If you pass **plain text** into normal component APIs, Vaadin escapes it.
- If you pass **HTML** into an API that renders HTML, you must ensure it is safe.

---

## Step 1: Prefer “no HTML” whenever possible

If you don’t need rich markup, the safest solution is to not generate HTML at all.

Use:

- `new Label("…")` (defaults to text)
- `setCaption("…")`
- `setPlaceholder("…")`
- `Notification.show("…")` (as text)

This avoids an entire class of security problems.

---

## Step 2: When you do need HTML, avoid `StringBuilder` + concatenation

You *can* build HTML with `StringBuilder`:

```java
String html = "<b>Message</b>: " + userProvidedMessage;
label.setContentMode(ContentMode.HTML);
label.setValue(html);
```

The problem is not performance—it’s correctness:

- you must remember to escape user input
- you must remember which APIs treat strings as HTML
- and one missed escape can become an XSS issue

That’s why this project uses a small `Html` utility.

---

## Step 3: Use the `Html` builder for structure + escaping

The `Html` utility in `vaadincreate-components` provides a tiny DOM-like builder:

- `text("...")` escapes text content
- `attr(key, value)` escapes attribute values
- `build()` returns a **sanitized** HTML string (via Jsoup)

Minimal example:

```java
String html = Html.div()
        .add(Html.strong().text("Message"))
        .add(Html.span().text(": " + userProvidedMessage))
        .build();

Label label = new Label(html, ContentMode.HTML);
```

Why this is safer than `StringBuilder`:

- the user-provided value is inserted through `text(…)`, so `<`/`&`/etc are escaped
- the final output is sanitized using a whitelist (unsafe tags/attrs removed)

---

## Step 4: Understand what `build()` sanitizes (and what it doesn’t)

Inside `Html.build()`, the resulting markup is cleaned with Jsoup using a relaxed safelist.

In this codebase the safelist is extended to allow:

- `id`, `class`, `style`, `tabindex`
- ARIA attributes defined in `AttributeExtension.AriaAttributes` (for accessibility)

This means dangerous constructs such as:

- `<script>…</script>`
- inline event handlers like `onclick="…"`

get removed.

Even so, the safest posture is still:

- treat *all* HTML input as hostile unless you own the source
- prefer inserting dynamic values via `text(…)`, not as raw markup

---

## Step 5: Use `.raw(…)` only for trusted fragments

The `Html` builder also has `.raw(trustedHtml)`.

Use it only when the HTML snippet is **not user-controlled** and you intentionally want to insert markup.

Typical “trusted HTML” examples:

- icon snippets coming from Vaadin itself (for example `VaadinIcons.*.getHtml()`)
- hard-coded internal templates you own

If a value can contain user input (database fields, admin notes, product names, etc), prefer:

- `.text(value)`

not:

- `.raw(value)`

A safe pattern when mixing an icon (trusted) and text (untrusted):

```java
String html = Html.span()
        .raw(VaadinIcons.INFO_CIRCLE.getHtml())
        .add(Html.span().text(" " + messageText))
        .build();
```

---

## Step 6: Sanitizing “HTML from outside” (only if you must)

Sometimes you receive HTML-ish content from elsewhere (database, integrations, etc). The best approach is to store and render it as plain text.

If you *must* render it as HTML, sanitize it explicitly before it hits `ContentMode.HTML`:

```java
String safeHtml = Utils.sanitize(possiblyUnsafeHtml);
label.setContentMode(ContentMode.HTML);
label.setValue(safeHtml);
```

This repository exposes `Utils.sanitize(…)` which delegates to `Html.sanitize(…)`.

Important: sanitizing is not magic. It’s a best-effort whitelist.

- `Html.sanitize(...)` is a convenience wrapper around Jsoup cleaning with a safelist tailored for this application; in many Vaadin 8 Maven setups Jsoup is already on the classpath transitively via Vaadin dependencies (and if it isn’t, add it explicitly).
- Keep the allowed markup small.
- Avoid allowing arbitrary links, images, and styles unless you really need them.

---

## Step 7: Recognize the “HTML rendering” hotspots in Vaadin 8

Besides `Label`, Vaadin 8 has other places where HTML strings are commonly used:

- **Tooltips / hover popups** via `setDescription(…, ContentMode.HTML)`
- **Grid column descriptions** via `setDescriptionGenerator(…, ContentMode.HTML)`

These are easy to overlook during review because they don’t look like “HTML views”, but they are.

Review tip:

- If you see `ContentMode.HTML`, treat it as a security-relevant change.

---

## If you need full HTML syntax support, consider a dedicated library

The `Html` utility in this repository is intentionally small: it covers a handful of tags, escapes text/attributes, and sanitizes output. If your UI needs more complete HTML support (tables, more tags, reusable fragments, conditional rendering, etc.), you can consider adopting a dedicated library.

Here are common options in the Java ecosystem that help you keep the “escape by default” property:

- **j2html**: Fluent Java HTML builder. Text nodes are escaped by default; you opt into raw HTML explicitly.
- **Template engines with auto-escaping** (good for larger blocks of markup):
        - **jte**: Java template engine with strong typing options; supports HTML templates with auto-escaping.
        - **Thymeleaf**: HTML template engine; can escape output depending on expression type and configuration.
        - **FreeMarker / Pebble / Mustache**: templating options that can escape output when configured appropriately.
- **HTML sanitizers** (if you must accept limited HTML from outside):
        - **OWASP Java HTML Sanitizer**: robust policy-based sanitization.

How to choose:

- If you want to keep composing small fragments in Java, an HTML builder like j2html is closest to the current approach.
- If you need bigger “page-like” chunks of HTML, templates are usually easier to read and review than chained method calls.
- If users/admins can provide HTML, you still need sanitization (escaping alone is not enough if you intend to allow markup).

No matter which library you choose, keep the same safety invariants:

- Escape dynamic values by default.
- Make “raw HTML insertion” loud and rare.
- Treat `ContentMode.HTML` as a security-sensitive API boundary.

---

## Quick checklist

Before merging a change that uses `ContentMode.HTML`, confirm:

- Dynamic values are inserted via `Html.*().text(…)` (escaped)
- `.raw(…)` is used only for truly trusted snippets (icons, constant templates)
- Any externally sourced HTML is run through `Utils.sanitize(…)` or rejected
- The HTML is only as rich as it needs to be (minimum surface area)

---

## Where to look in this codebase

Examples of the “safe builder + ContentMode.HTML” style:

- `PurchaseHistoryGrid`: details rows built with `Html.*` then rendered with `new Label(..., ContentMode.HTML)`
- `PurchaseWizard`: review/summary HTML built with `Html.*`
- `BookGrid`: HTML hover popup built with `Html.*` for a Grid description generator
- `LoginView`: heading + supporting text built with `Html.*`

Utility implementation:

- `vaadincreate-components/src/main/java/org/vaadin/tatu/vaadincreate/components/Html.java`
- `vaadincreate-ui/src/main/java/org/vaadin/tatu/vaadincreate/util/Utils.java` (sanitization helper)

