# How To Show Non-Interactive, Accessible Details in a Vaadin 8 Grid

Vaadin 8 `Grid` has a handy “details row” feature (`setDetailsGenerator`) for showing extra information per row.

The trap: it’s easy to make something that *looks* fine visually, but is awkward for keyboard users and silent for screen readers.

This tutorial shows a simple pattern for **non-interactive** details content that is still accessible:

- A clear **toggle control** per row (with `aria-expanded` and an accessible name)
- A details row that is **readable text only** (no focusable widgets)
- A small amount of ARIA so screen readers **announce** newly revealed details

The examples mirror the working approach used in `PurchaseHistoryGrid`.

---

## Goal and constraints

We want:

1. Keyboard-accessible way to open/close row details
2. Screen reader users to hear *something* when details appear
3. Details content to remain **non-interactive** (pure text)

We intentionally avoid putting Buttons, Links, Fields, etc. inside the details row.

![Accessible grid details flow](images/diagrams/svg/grid-accessible-details-aria-flow.svg)

*Figure: Toggle state changes, details-row rendering, and aria-live announcement sequence for non-interactive details content.*

---

## Step 1: Make the Grid itself a named region

A Grid is a big chunk of UI. Giving it a role and accessible name helps screen reader users orient themselves.

In Vaadin 8 you often need an extension to set arbitrary attributes on the top-level DOM element. This project uses `AttributeExtension`.

Minimal pattern:

```java
grid.setAccessibleNavigation(true);
AttributeExtension.of(grid).setAttribute("role", "region");
AttributeExtension.of(grid).setAttribute("aria-label", "Purchase history");
```

Notes:

- `setAccessibleNavigation(true)` improves keyboard navigation within the Grid.
- `role="region"` plus `aria-label` makes the Grid show up as a named landmark in many screen reader modes.

---

## Step 2: Add a dedicated toggle button column

Relying on “click the row” is convenient for mouse users, but **a button is the predictable keyboard/screen-reader control**.

In the reference implementation, the first column is an icon-only toggle button.

Key accessibility pieces:

- Give the button an accessible name (`aria-label`) like “Open” / “Close”
- Keep its state in sync with the details row using `aria-expanded="true|false"`

Minimal pattern (adapt to your item type):

```java
grid.addComponentColumn(item -> {
    Button toggle = new Button();

    boolean open = grid.isDetailsVisible(item);
    toggle.setIcon(open ? VaadinIcons.ANGLE_DOWN : VaadinIcons.ANGLE_RIGHT);

    // Accessible name for an icon-only button
    AttributeExtension.of(toggle).setAttribute("aria-label", open ? "Close" : "Open");

    // State for assistive tech
    AttributeExtension.of(toggle).setAttribute("aria-expanded", String.valueOf(open));

    toggle.addStyleNames(ValoTheme.BUTTON_ICON_ONLY, ValoTheme.BUTTON_BORDERLESS);

    toggle.addClickListener(e -> {
        boolean nowOpen = !grid.isDetailsVisible(item);
        grid.setDetailsVisible(item, nowOpen);

        toggle.setIcon(nowOpen ? VaadinIcons.ANGLE_DOWN : VaadinIcons.ANGLE_RIGHT);
        AttributeExtension.of(toggle).setAttribute("aria-label", nowOpen ? "Close" : "Open");
        AttributeExtension.of(toggle).setAttribute("aria-expanded", String.valueOf(nowOpen));
    });

    return toggle;
}).setWidth(50);
```

Why this works:

- Keyboard users can Tab to the button and use Enter/Space.
- Screen readers announce the button’s name (from `aria-label`).
- `aria-expanded` communicates the open/closed state.

Optional improvement (if you can reliably give the details container a unique `id`): also set `aria-controls` to point at that element. Vaadin 8 Grid details DOM is not always easy to target, so this tutorial keeps it optional.

---

## Step 3: Generate details content as **plain text** (non-interactive)

For non-interactive details, a simple `Label` is often enough.

The reference pattern builds a small trusted HTML fragment (bold labels + line breaks) and places it into a `Label` with `ContentMode.HTML`.

Minimal pattern:

```java
grid.setDetailsGenerator(item -> {
    String html = Html.div().style("padding: 10px;")
            .add(Html.strong().text("Order id"))
            .add(Html.span().text(": " + item.getId()))
            .add(Html.br())
            .add(Html.strong().text("Total"))
            .add(Html.span().text(": " + item.getTotal()))
            .build();

    return new Label(html, ContentMode.HTML);
});
```

Important detail: treat the details row as **content**, not a mini-form.

- Don’t put focusable components inside the details row.
- Don’t rely on hover tooltips for information.
- Prefer short, readable lines with clear labels.

---

## Step 4: Make newly shown details announced by screen readers

A “details row opened” interaction often changes content **without moving focus**.

If nothing is announced, screen reader users may not realize anything happened.

The reference implementation wraps the details in a container with:

- `role="alert"`
- `aria-live="assertive"`

Conceptually:

```java
Html.Div container = Html.div();
container.attr("aria-live", "assertive");
container.attr("role", "alert");
```

When that container becomes visible / updates, many screen readers will announce it.

Practical guidance:

- Prefer `aria-live="polite"` for non-urgent informational updates.
- Use `assertive` only when you *really* want to interrupt.
- If the details content is long, consider using `aria-atomic="true"` so the whole message is read consistently.

---

## Step 5: Keep mouse convenience, but don’t depend on it

The reference Grid also toggles details on row click:

```java
grid.addItemClickListener(e -> {
    if (e.getItem() != null) {
        grid.setDetailsVisible(e.getItem(), !grid.isDetailsVisible(e.getItem()));
        grid.getDataProvider().refreshItem(e.getItem());
    }
});
```

That’s fine as a convenience.

Accessibility takeaway: **the row-click behavior should be “extra”; the button is the real accessible control**.

---

## A quick checklist

Use this as a pre-merge sanity check:

- The details toggle is a real `Button` (or a component with `role="button"` + keyboard handlers).
- Icon-only toggles have an accessible name (`aria-label` or visible caption).
- Toggle state is reflected with `aria-expanded`.
- Details content is plain text and does not introduce extra tab stops.
- Details appearance is announced (`aria-live`), or focus is moved intentionally (not recommended if content is non-interactive).
- The Grid is a named region (`role="region"` + `aria-label`) so users can find it.

---

## Common pitfalls (Vaadin 8 edition)

- **Using only an icon** without `aria-label`: screen readers will announce it as “button” with no name.
- **Putting interactive components into details**: keyboard focus order becomes confusing and you’re effectively building a hidden form.
- **Overusing `role="alert"`**: assertive live regions can become noisy fast.
- **Relying on row click**: it’s not a predictable keyboard interaction unless you also provide a focusable control.

---

## Where to look in this codebase

If you want a complete, working reference, see the existing implementation:

- `vaadincreate-ui/src/main/java/org/vaadin/tatu/vaadincreate/purchases/PurchaseHistoryGrid.java`
  - Toggle button with `aria-label` + `aria-expanded`
  - Details generator with `role="alert"` + `aria-live`
- `vaadincreate-components/src/main/java/org/vaadin/tatu/vaadincreate/components/AttributeExtension.java`
  - Utility for setting ARIA attributes in Vaadin 8

