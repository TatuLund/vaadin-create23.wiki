# How to Customize the Valo Theme in Vaadin 8

This guide shows how to take the stock **Valo** theme in Vaadin 8 and turn it into a focused, application-specific look and feel.

All examples are based on the theme in this project: the `VaadinCreateTheme` Java helper and the `vaadincreate` SCSS theme under `src/main/webapp/VAADIN/themes/vaadincreate/`.

The same patterns work for any Vaadin 8 app that uses Valo.

---

## 1. Start from Valo and Override Its Parameters

Valo is a **configurable base theme**. You rarely want to write everything from scratch – instead, you:

1. Set or override Valo parameters (colors, fonts, sizing, spacing).
2. Import Valo.
3. Wrap everything in your own theme mixin and include that mixin from `styles.scss`.

In this project, the `vaadincreate.scss` file starts by overriding global Valo variables **before** importing Valo:

```scss
// Global variable overrides. Must be declared before importing Valo.

$v-app-loading-text: "Vaadin Create '23";
$v-luminance-threshold: 180 !default;

$valo-menu-background-color: rgb(59, 63, 66) !default;

$v-focus-color: rgb(33, 101, 161) !default;
$v-error-indicator-color: #eb1937 !default;
$v-friendly-color: rgb(45, 166, 73);

$v-font-size: 15px !default;
$v-font-weight: 400 !default;
$v-unit-size: 32px !default;

$v-layout-margin-top: round($v-unit-size / 1.5) !default;
$v-layout-margin-right: $v-layout-margin-top !default;
$v-layout-margin-bottom: $v-layout-margin-top !default;
$v-layout-margin-left: $v-layout-margin-top !default;
$v-layout-spacing-vertical: round($v-unit-size / 1.8) !default;
$v-layout-spacing-horizontal: round($v-unit-size / 1.8) !default;

@import "../valo/valo.scss";
```

**Pro tips:**

- **Always set Valo variables before `@import "../valo/valo.scss";`**. Valo reads these once when it is compiled.
- Use **semantic parameters** instead of hard-coding all colors later. Changing `$v-focus-color` or `$v-font-size` has a global effect.
- Keep your **layout rhythm** consistent by basing margins and spacing on `$v-unit-size`.

Relevant docs: *Vaadin 8 – Valo Theme → Basic Use*.

---

## 2. Wrap Your Theme in a Mixin

Instead of styling directly in `vaadincreate.scss`, this project defines a theme mixin that:

- Includes Valo.
- Includes all app-specific mixins.
- Adds a few global tweaks.

```scss
@mixin vaadincreate {
  // Import Valo's component styles
  @include valo;

  // View specific styles
  @include login;
  @include books;
  @include about;
  @include admin;
  @include dashboard;
  @include error;
  @include utilities;
  @include responsive;

  // Global, non-view-specific tweaks
  --color-available: #2dd085;
  --color-coming: #ffc66e;
  --color-discontinued: #f54993;

  .v-spacing {
    height: 10px;
  }

  .valo-menu-toggle {
    color: $highlight-contrast-color;
  }

  .valo-menu-item {
    padding: 4px 32px 4px 16px;
  }

  // ... more global rules
}
```

**Pro tips:**

- **Always include Valo via `@include valo;` inside your mixin** – this gives you the base component styles.
- Split the theme into **feature- or view-specific mixins** (`login`, `books`, `dashboard`, etc) so the main file stays readable.
- Keep **global tweaks** (loading indicators, browser quirks, etc.) at the bottom of the mixin.

To use this mixin, your `styles.scss` should include something like:

```scss
@import "vaadincreate/vaadincreate.scss";

@include vaadincreate;
```

---

## 3. Use a Java Helper for Style Names

Instead of scattering literal style names across the UI code, this project keeps them in a dedicated Java class:

```java
@NullMarked
public final class VaadinCreateTheme {

    private VaadinCreateTheme() {}

    public static final String LOGINVIEW = "loginview";
    public static final String LOGINVIEW_FORM = "loginview-form";
    public static final String BOOKVIEW = "bookview";
    public static final String BOOKVIEW_GRID = "bookview-grid";
    public static final String DASHBOARD = "dashboard";
    public static final String DASHBOARD_CHART = "dashboard-chart";
    public static final String BUTTON_CANCEL = "cancel";

    public static final String GRID_NO_STRIPES = "no-stripes";
    public static final String GRID_NO_BORDERS = "no-borders";
    public static final String GRID_NO_CELL_FOCUS = "no-cell-focus";
    public static final String GRID_ROW_FOCUS = "row-focus";
}
```

Usage in views:

```java
layout.addStyleName(VaadinCreateTheme.BOOKVIEW);
grid.addStyleName(VaadinCreateTheme.BOOKVIEW_GRID);
cancelButton.addStyleName(VaadinCreateTheme.BUTTON_CANCEL);
```

**Pro tips:**

- A **central style-name class** prevents typos and makes renaming a style trivial.
- Group style names by view or component to keep the class navigable.
- Keep **pure CSS class constants** and **CSS custom property names** (if any) clearly separated.
- In the SCSS theme, view-specific rules follow the same convention: a short view root class (for example `.loginview`, `.bookview`, `.dashboard`) and hyphenated sub-parts (for example `.bookview-gridwrapper`, `.adminview-userform`), so it is easy to see how each Java constant maps to concrete CSS classes.

The `utilities` mixin follows the same idea for **cross-cutting variants**: it defines reusable styles such as Grid helpers (`.no-stripes`, `.no-borders`, `.no-cell-focus`, `.row-focus`), a scrollable CheckBoxGroup, and a cancel button variant, which are then exposed via Java style-name constants so you can toggle them from the UI code without touching the theme.

---

## 4. Bridge SCSS Variables and CSS Custom Properties

This project uses both **SCSS variables** and **CSS custom properties (variables)** to keep colors configurable from Java as well as from CSS.

In `vaadincreate.scss`:

```scss
$color-available: var(--color-available) !default;
$color-coming: var(--color-coming) !default;
$color-discontinued: var(--color-discontinued) !default;

@mixin vaadincreate {
  @include valo;

  // Define default CSS variables
  --color-available: #2dd085;
  --color-coming: #ffc66e;
  --color-discontinued: #f54993;

  // ... use $color-available, etc. in SCSS rules
}
```

In Java, reusable color strings are exposed via constants:

```java
public static final String COLOR_AVAILABLE = "var(--color-available, green)";
public static final String COLOR_COMING = "var(--color-coming, orange)";
public static final String COLOR_DISCONTINUED = "var(--color-discontinued, red)";
```

**Pro tips:**

- Use **CSS custom properties** for values you may want to change **at runtime** or from outside the theme.
- Mirror those properties in SCSS variables so you can still use **Valo helpers** like `valo-font-color(...)` and `lighten(...)`.
- The Java constants allow you to reuse the same colors, for example in chart configurations or inline styles, without duplicating literals.

---

## 5. Customize the Valo Menu and Focus Styles

The theme fine-tunes the Valo menu and focus indicators to match the app shell and accessibility needs:

```scss
$valo-menu-background-color: rgb(59, 63, 66) !default;
$v-focus-color: rgb(33, 101, 161) !default;

@mixin vaadincreate {
  @include valo;

  .valo-menu-toggle {
    color: $highlight-contrast-color;
  }

  .valo-menu-item {
    padding: 4px 32px 4px 16px;
  }

  .valo-menu {
    color: valo-font-color($valo-menu-background-color, 0.8);

    .valo-menu-item.selected .v-icon {
      color: lighten($v-focus-color, 25%);
    }
  }

  .v-tabsheet-tabitemcell:focus {
    text-shadow: $v-focus-color 1px 0 1px;
  }

  .v-tabsheet-tabcontainer:focus-within {
    box-shadow: 0 1px 0 0 $v-focus-color;
  }

  .v-formlayout-row:focus-within .v-caption,
  .v-has-caption:focus-within .v-caption {
    color: $v-focus-color;
  }
}
```

**Pro tips:**

- Use Valo helpers (`valo-font-color`, `lighten`, etc.) to maintain **good contrast** automatically.
- Customize **focus styles** (tabs, captions, menu items) so keyboard users can clearly see where focus is.
- When adjusting the menu, work with Valo’s **existing class structure** (`.valo-menu`, `.valo-menu-item`, `.valo-menu-toggle`) instead of rewriting it.

Relevant docs: *Vaadin 8 – Valo Theme → Mixins and Functions*.

---

## 6. Replace the Default Loading Indicator

Instead of the default thin loading bar, this theme replaces the loading indicator with a **centered spinner animation**:

```scss
@keyframes rotation {
  0% { transform: rotate(0deg); }
  100% { transform: rotate(360deg); }
}

@mixin vaadincreate {
  @include valo;

  .v-loading-indicator {
    width: 48px;
    height: 48px;
    border: 5px solid $v-focus-color;
    border-bottom-color: transparent;
    border-radius: 50%;
    display: inline-block;
    background-color: transparent;
    box-sizing: border-box;
    --spinner-speed: 1s;
    animation: rotation var(--spinner-speed) linear infinite !important;
    position: fixed;
    top: 47%;
    left: 47%;
  }

  .v-loading-indicator.second.v-loading-indicator-delay {
    border: 5px solid $v-error-indicator-level-warning-color;
    border-bottom-color: transparent;
    --spinner-speed: 1.5s;
  }

  .v-loading-indicator.third.v-loading-indicator-wait {
    border: 5px solid $v-error-indicator-color;
    border-bottom-color: transparent;
    --spinner-speed: 2s;
  }
}
```

**Pro tips:**

- Target the **standard Vaadin loading indicator selectors** (`.v-loading-indicator`, `.v-loading-indicator-delay`, `.v-loading-indicator-wait`) so you do not need any Java changes.
- Adjust the animation **speed and color** based on loading phase for clearer feedback.
- Always test on **slow connections** or with throttling to ensure the indicator looks good and does not flicker.

---

## 7. Handle Browser and Component Quirks in the Theme

Some styling issues are easier to fix in the theme than in Java. This project keeps such fixes in the SCSS theme:

```scss
@mixin vaadincreate {
  @include valo;

  // CustomField quirk: make inner input use full width
  .v-customcomponent {
    input { width: 100%; }
  }

  // Hide spinner buttons from number input
  input[type=number]::-webkit-inner-spin-button,
  input[type=number]::-webkit-outer-spin-button {
    -webkit-appearance: none;
    margin: 0;
  }

  input[type=number] {
    appearance: textfield;
  }
}
```

**Pro tips:**

- Centralize **workarounds and browser quirks** in the theme instead of scattering inline styles.
- Comment these rules clearly so future maintainers know they are intentional fixes.
- Where possible, **target Vaadin’s generated structure** (`.v-customcomponent`, etc.) rather than specific app IDs.

---

## 8. Make the Theme Responsive with Dedicated Mixins

Responsiveness is handled via a separate `responsive` mixin, imported after the other ones:

```scss
@import "mixins/login.scss";
@import "mixins/books.scss";
@import "mixins/about.scss";
@import "mixins/admin.scss";
@import "mixins/dashboard.scss";
@import "mixins/error.scss";
@import "mixins/utilities.scss";
@import "mixins/responsive.scss";
```

Inside `@mixin vaadincreate`, the responsive rules are applied after the others:

```scss
@mixin vaadincreate {
  @include valo;

  @include login;
  @include books;
  @include about;
  @include admin;
  @include dashboard;
  @include error;
  @include utilities;
  @include responsive;
}
```

**Pro tips:**

- Put **responsive overrides last** so they can override earlier desktop-focused rules.
- Keep breakpoints and layout adjustments in a **single responsive mixin** to avoid scattering media queries.
- Test views **from smallest to largest** screen widths so you catch layout regressions early.

In Java, remember to enable Vaadin's responsive features for the UI, for example in `AppLayout`:

```java
Responsive.makeResponsive(ui);
```

When enabled, Vaadin's `Responsive` helper adds size-range attributes (such as `width-range`) to the root `.v-ui` element. The `responsive` mixin then uses those attributes instead of raw media queries. For example, in this project the menu and book view adapt when the UI width is `0-800px`:

```scss
.v-ui[width-range~="0-800px"] {
  .valo-menu-item {
    display: none;
  }

  .valo-menu-valo-menu-visible .valo-menu-item {
    display: block;
  }
}
```

This keeps the **Java side** focused on enabling responsiveness once, while the **theme** defines how each width range should look.

---

## 9. Summary: A Maintainable Valo Customization Approach

The pattern used in this project is a solid template for customizing Valo in Vaadin 8:

1. **Start from Valo**
   - Define Valo variables (`$v-font-size`, `$v-focus-color`, `$v-unit-size`, etc.) before importing Valo.
   - Use Valo’s mixins and functions instead of duplicating CSS logic.

2. **Create a theme mixin**
   - Wrap `@include valo;` and your own mixins inside a single `@mixin mytheme { ... }`.
   - Include that mixin from `styles.scss`.

3. **Use a Java style-name helper**
   - Centralize style names in a `MyTheme` Java class.
   - Refer to styles via constants instead of string literals.

4. **Bridge SCSS and CSS variables where useful**
   - Expose important colors as CSS custom properties and mirror them in SCSS.
   - Reuse those from Java when configuring components like charts.

5. **Polish UX details**
   - Customize menu and focus styles for accessibility.
   - Replace the loading indicator with a clear, on-brand animation.
   - Collect browser and component quirks in the SCSS theme.

Following these practices keeps your Valo-based Vaadin 8 theme:

- **Consistent** (centralized variables and style names)
- **Maintainable** (modular mixins and clear structure)
- **Accessible** (good focus indication and contrast)
- **Polished** (custom loading indicator and responsive layout)

For the full list of Valo theme variables and functions, see the official documentation: https://vaadin.com/api/valo/#variable-v-included-components
