# How To Use Composite Pattern in Vaadin 8

If you have built a few Vaadin 8 views, you have probably seen this happen:

- One view class starts with "just a few fields"
- Then event listeners and validation logic get added
- Then responsive behavior and i18n logic arrive
- Finally, the class becomes hard to test, hard to reuse, and hard to reason about

The Composite pattern is one of the simplest ways to stop that growth from getting out of hand.

In Vaadin 8, `com.vaadin.ui.Composite` lets you wrap a component tree behind a focused API. Instead of exposing your entire internal layout, you expose only operations that matter to the rest of the app.

This tutorial explains when to use Composite in Vaadin 8, how to structure it, and what to avoid, based on patterns used in this project.

## Why Composite in Vaadin 8?

Composite helps you:

- Keep internals private: callers do not need to know your layout structure
- Create reusable UI building blocks: same widget can be used in multiple views
- Improve maintainability: changes to internal components do not leak outside
- Encapsulate behavior with markup: validation, keyboard shortcuts, accessibility, state transitions

### Typical signs you should extract a Composite

- You repeat a group of UI fields in multiple places
- A view contains a "sub-widget" with its own state and events
- You need a clean public API like `setItems(...)`, `show(...)`, `addSaveListener(...)`
- You want to unit-test a widget behavior in isolation

## Real examples from vaadincreate-ui

The module contains many Composite-based components. A few representative ones:

- `LoginView`: wraps a full login content tree and lifecycle behavior
- `BookForm`: wraps a complex editor with binder, keyboard shortcuts, and domain events
- `SidePanel`: wraps animation and visibility mechanics behind `show(boolean)`
- `ComponentList<T, V extends Component>`: reusable list-like widget with `setItems/addItem/removeItem`
- `TabNavigator`: encapsulates tab navigation and URL fragment handling
- `AppLayout.Navigation`: nested Composite used to encapsulate app menu internals

You can see the key idea repeated: set one composition root, keep internals private, expose a small API.

## The basic structure

Minimal Vaadin 8 Composite:

```java
public class UserCard extends Composite {

    private final CssLayout root = new CssLayout();
    private final Label name = new Label();
    private final Button edit = new Button("Edit");

    public UserCard() {
        root.addComponents(name, edit);
        setCompositionRoot(root);
    }

    public void setUserName(String value) {
        name.setValue(value);
    }

    public void addEditListener(Button.ClickListener listener) {
        edit.addClickListener(listener);
    }
}
```

That is the core pattern.

- Internal components stay private
- `setCompositionRoot(...)` is done once
- Public methods describe intent, not implementation details

## Pattern 1: Composite as a reusable widget

`ComponentList<T, V extends Component>` is a good example of building a reusable, generic UI block.

It hides a `Grid` inside a `Panel`, but exposes a clear API:

- `setItems(Collection<T>)`
- `addItem(T)`
- `removeItem(T)`

This keeps calling code clean and avoids leaking grid setup details everywhere.

Minimal shape:

```java
public class ItemList<T> extends Composite {
    private final Grid<T> grid = new Grid<>();
    private final Panel panel = new Panel(grid);
    private ListDataProvider<T> data;

    public ItemList() {
        setCompositionRoot(panel);
    }

    public void setItems(Collection<T> items) {
        data = new ListDataProvider<>(items);
        grid.setDataProvider(data);
    }
}
```

## Pattern 2: Composite as behavior boundary

`SidePanel` wraps not only layout, but also behavior that would otherwise clutter parent views:

- CSS class toggling
- Browser-side timing for animation
- ARIA attributes

Instead of parent view code manually changing styles and JS details, parent calls:

```java
sidePanel.show(true);  // slide in
sidePanel.show(false); // slide out
```

This is exactly where Composite shines: implementation complexity stays local.

## Pattern 3: Composite for event-driven forms

`BookForm` demonstrates a larger Composite that owns:

- field components
- binder validation
- keyboard shortcuts
- custom domain events (save/delete/discard/cancel/navigation)

The parent view does not manipulate internals directly. It subscribes to events and calls high-level methods like `showForm(...)` and `editProduct(...)`.

This gives you a cleaner separation between UI mechanics and screen-level orchestration.

Want to know more about event based decoupling, read this tutorial next: [How to Use the Vaadin 8 Component Event Bus](https://github.com/TatuLund/vaadin-create23/wiki/How-to-Use-the-Vaadin-8-Component-Event-Bus)

## Pattern 4: Nested Composite for sub-areas

`AppLayout.Navigation` is a Composite inside a bigger shell component. This is a useful pattern when one section has its own responsibilities.

Nested Composite benefits:

- separates menu internals from shell-level navigation logic
- makes accessibility attributes and selection logic local
- avoids one giant class with mixed responsibilities

## Pros and cons

### Pros

- Better encapsulation of UI internals
- Smaller, intention-revealing APIs
- Reusability across views
- Easier refactoring of internal layout
- Better testability of widget behavior

### Cons

- Too many tiny Composites can fragment code
- Event wiring can become verbose if over-abstracted
- Debugging can require jumping through more classes
- If API is poorly designed, callers may still need internal access

Rule of thumb: extract a Composite when it has a clear responsibility and at least one meaningful public operation.

## Common pitfalls in Vaadin 8

### 1. Treating Composite as a plain helper class

A Composite should represent a UI component with a composition root.

If a class mostly controls a `Window` instance but is not itself used as a component root, consider whether it should:

- be a `Window` subclass, or
- be a plain controller/helper class

Choose the abstraction that matches usage.

### 2. Leaking internal components

Avoid public getters like `getInternalLayout()` unless truly needed.

Prefer intent-based methods:

- `setItems(...)`
- `setReadOnly(boolean)`
- `addConfirmedListener(...)`

### 3. Missing lifecycle cleanup

If you add listeners on attach, remove or deregister them on detach/close to prevent leaks and duplicate listeners.

### 4. Mixing container logic and domain logic

Keep domain/business decisions outside the Composite when possible. Composite should own UI behavior and interaction details.

## A practical extraction recipe

When refactoring a large Vaadin 8 view:

1. Identify one coherent sub-area (for example, filter bar, editor form, side panel).
2. Move only that area into a new Composite class.
3. Create a small public API using intent-based methods and listener registration.
4. Keep internal fields private.
5. Wire parent view to events and high-level operations only.
6. Add tests for the new Composite behavior.

Do this incrementally. One good Composite extraction often simplifies the rest of the view automatically.

## Final takeaway

In Vaadin 8, Composite is not just a UI wrapper. Used well, it is a boundary:

- boundary for layout internals
- boundary for behavior
- boundary for responsibilities

The vaadincreate-ui codebase shows this pattern across forms, navigators, side panels, and shell navigation. If your views are growing too wide, Composite is one of the safest first refactorings to apply.
