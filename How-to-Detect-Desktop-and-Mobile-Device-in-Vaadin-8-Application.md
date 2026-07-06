# How to Detect Desktop/Mobile Device in Vaadin 8 Application

### Overview

This article documents a robust pattern for **detecting mobile versus desktop in Vaadin 8** and applying the result to interaction differences that CSS media queries alone cannot solve. The example use case is a compact approve/reject action column that is **revealed on hover on desktop** but must be **always visible on touch devices** because hover does not exist.

---

### Problem

**Interaction mismatch:** A neat desktop pattern — hiding action buttons and revealing them on row hover — is unusable on touch devices because there is no hover.  
**The goal:** keep the hover reveal on desktop while ensuring touch users always see and can tap the approve/reject buttons.

---

### Detection Strategy

**Principle:** prefer capability detection over UA sniffing and combine capability checks with a breakpoint to avoid misclassifying touchscreen laptops.

**Recommended heuristic**

```js
const noHover = window.matchMedia('(hover: none)').matches;
const coarse = window.matchMedia('(pointer: coarse)').matches;
const smallScreen = window.matchMedia('(max-width: 900px)').matches;
const isMobile = (noHover && coarse) || smallScreen;
```

**Why this works**

- **`hover` and `pointer`** detect input capability and are more meaningful for interaction semantics than viewport width alone.  
- **Combining with a width breakpoint** prevents many touchscreen laptops from being treated as phones.  
- **Avoid UA sniffing** because it is brittle and easily spoofed.

---

### Implementation

#### Add class in AppLayout.attach

**Where to add the class**

- Add either `mobile` or `desktop` to the **AppLayout DOM element** when the layout is attached.  
- Do **not** rely on `v-ui` or `body` or the theme root element.

**Why AppLayout**

- `v-ui` classes are mutated by Vaadin at runtime and custom classes can be removed.  
- The theme root element (for example `.v-app.vaadincreate`) is the SASS root; placing the class on the same element breaks SASS descendant selectors.  
- `body` is outside the theme scope and will not match SASS-nested selectors.  
- **AppLayout is the first stable descendant inside the theme root** where a persistent class can be placed and SASS selectors will match.

**Example Vaadin attach snippet**

```java
// run this from AppLayout.attach() or equivalent client-side JS executed when AppLayout is present
Page.getCurrent().getJavaScript().execute(
  "var noHover = window.matchMedia('(hover: none)').matches;" +
  "var coarse = window.matchMedia('(pointer: coarse)').matches;" +
  "var smallScreen = window.matchMedia('(max-width: 900px)').matches;" +
  "var isMobile = (noHover && coarse) || smallScreen;" +
  "var el = document.querySelector('.applayout');" +
  "if (el) el.classList.add(isMobile ? 'mobile' : 'desktop');"
);
```

#### SASS rules scoped to theme root

**SASS nesting requirement**

Because your theme is compiled with SASS and the root is something like `.v-app.vaadincreate`, nested rules such as:

```scss
.v-app.vaadincreate {
  .desktop {
    // compiled to .v-app.vaadincreate .desktop { ... }
  }
}
```

require `.desktop` to be a **descendant** of `.v-app.vaadincreate`. AppLayout satisfies that requirement.

**Example SCSS for the approve/reject column**

```scss
.v-app.vaadincreate {
  .applayout.desktop {
    #purchase-approvals-grid .v-csslayout .v-widget {
      display: none;
    }

    #purchase-approvals-grid .v-grid-row-focused .v-csslayout .v-widget,
    #purchase-approvals-grid td:hover .v-csslayout .v-widget {
      display: inline-block;
    }
  }

  .applayout.mobile {
    #purchase-approvals-grid .v-csslayout .v-widget {
      display: inline-block !important;
    }
  }
}
```

**Result**

- **Desktop:** buttons hidden by default, revealed on row hover or row focus.  
- **Mobile:** buttons always visible and tappable.

---

### Pitfalls and testing

**Touchscreen laptops**

- Many touchscreen laptops report `hover: none` and `pointer: coarse`. The width check prevents misclassification. Test on Surface and hybrid devices.

**SASS nesting**

- Do not place `mobile`/`desktop` on the theme root or on the same element as the theme root because SASS nesting compiles to descendant selectors and will not match same-element classes.

**Vaadin class rewriting**

- Avoid `v-ui` for persistent classes because Vaadin may rewrite its class list at runtime and remove custom classes.

**Window resizing**

- Decide whether a small desktop browser window should be treated as mobile. If not, require `pointer: coarse` in addition to `max-width` when classifying as mobile.

**Accessibility**

- Ensure tooltips, ARIA labels, and keyboard focus reveal the same actions as hover for keyboard users. Use `:focus` and explicit focus styles.

**Performance**

- Run detection once on attach and optionally on `resize` or `orientationchange` if you want dynamic switching. If you switch classes dynamically, ensure CSS transitions and component state handle reflow gracefully.

---

### Alternatives and further reading

**Alternatives**

- Use pure CSS media queries for layout changes and capability queries for interaction semantics.  
- Use server-side heuristics only as a fallback, but prefer client-side capability detection for interaction behavior.

**Further reading**

- MDN docs on `hover` and `pointer` media features.  
- SASS nesting semantics and how nested selectors compile to CSS.  
- Vaadin 8 theming and lifecycle notes about attach/detach and DOM class mutation.

---

**Summary**

- Detect input capability with `matchMedia('(hover)')` and `matchMedia('(pointer)')`, combine with a breakpoint to avoid touchscreen laptop false positives.  
- Add `mobile` or `desktop` to **AppLayout** in `attach()` so the class persists and sits inside the theme root.  
- Scope SASS rules under the theme root so compiled selectors match.  
- Use the approve/reject hover pattern on desktop and always show actions on mobile to preserve usability.