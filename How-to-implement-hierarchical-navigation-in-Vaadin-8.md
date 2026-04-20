# How to implement hierarchical navigation in Vaadin 8 (Navigator + TabSheet)

Vaadin 8’s `Navigator` is great for switching between *top-level* views, but it’s intentionally flat: one URL fragment → one `View`.

In real applications you often need *two layers* of navigation:

1. **App-level navigation** (e.g. `About`, `Books`, `Purchases`, `Admin`) – what Vaadin 8 `Navigator` is good at.
2. **In-view sub-navigation** (e.g. tabs inside `Purchases`, tabs inside `Admin`) – where `Navigator` alone starts to feel too limited.

This project implements a pragmatic pattern:

- `AppLayout` provides the first layer using Vaadin 8 `Navigator`.
- `TabNavigator` + `TabView` provide the second layer using a `TabSheet` that **syncs the selected tab into the URL fragment**.

You end up with URLs like:

- `#!purchases` → Purchases view (default tab)
- `#!purchases/approvals` → Purchases view, *Approvals* tab
- `#!admin/users` → Admin view, *Users* tab

The key trick is: **update the fragment without triggering Navigator navigation**.

---

## The mental model

Think of the UI as a shell and two routing layers:

- **Layer 1 (Navigator)**: selects the *page* (`View`) and decides who can enter it.
- **Layer 2 (TabNavigator)**: selects the *tab* (a `ComponentContainer`) inside that view.

![Hierarchical navigation URL flow](images/diagrams/svg/hierarchical-navigation-url-flow.svg)

*Figure: Two-layer routing model and URL fragment evolution for deep-linkable tab navigation.*

`Navigator` still “owns” the URL, but the view delegates the `parameters` part to `TabNavigator`.

---

## Step 1: Create the app shell (Layer 1)

The shell is built around Vaadin 8’s `Navigator`.

In this project:

- `AppLayout` creates and installs the `Navigator`.
- `VaadinCreateUI` registers the app-level views via `appLayout.addView(...)`.

The important takeaway: **your top-level views must be navigable by a stable path**, like `purchases` or `admin`.

---

## Step 2: Define a “tab view” contract (Layer 2)

A tab needs three things:

1. A stable name that can live in the URL.
2. A lifecycle hook when the tab becomes active.
3. (Optional) a shared default behavior.

That’s what `TabView` provides.

Minimal version (conceptually):

```java
public interface TabView {
  String getTabName();
  void enter(ViewChangeEvent event);
}
```

In this codebase, `TabView` also contains:

- a small `ViewChangeEvent` that includes old/new tab
- a `ViewChangeListener` you can subscribe to
- a `openingView(...)` default helper (sets page title, assistive notification, telemetry)

---

## Step 3: Build a `TabNavigator` around `TabSheet`

`TabNavigator` is a `Composite` wrapping a `TabSheet`.

It does two jobs:

1. **UI switching:** select a tab in the `TabSheet`.
2. **Deep-linking:** keep the URL fragment in sync with the selected tab.

The important mechanics:

- When the selected tab changes, `TabNavigator`:
  - reads the selected tab’s `getTabName()`
  - updates the fragment to `!<baseViewName>/<tabName>`
  - calls `tab.enter(...)`
  - notifies any tab change listeners

The fragment update is the key line:

```java
page.setUriFragment("!" + baseViewName + "/" + tabName, false);
```

That `false` is crucial: it updates the browser URL **without telling Navigator to navigate again**.

---

## Step 4: Use it from a top-level view (Purchases example)

Your top-level view acts as the bridge:

- It creates the tabs once.
- It adds them to `TabNavigator`.
- It chooses the initial tab based on `Navigator` parameters.

In this project, `PurchasesView.enter(...)` does exactly this:

- If parameters are empty → select a default tab
- Else → `tabNavigator.navigate(params)`

Minimal pattern:

```java
@Override
public void enter(ViewChangeEvent event) {
  if (tabNavigator == null) {
    setupTabNavigator();
  }

  String params = event.getParameters();
  if (params.isEmpty()) {
    tabNavigator.navigate(defaultTab);
  } else {
    tabNavigator.navigate(params);
  }
}
```

And `setupTabNavigator()` is basically:

```java
tabNavigator = new TabNavigator(VIEW_NAME);

tabNavigator.addTabView(historyTab,  "History",   VaadinIcons.TIME_BACKWARD);
tabNavigator.addTabView(approvalsTab,"Approvals", VaadinIcons.CHECK);
tabNavigator.addTabView(statsTab,    "Stats",     VaadinIcons.CHART);

addComponent(tabNavigator);
```

### Choosing tab names

`TabNavigator.navigate(String)` searches tabs by:

```java
tabView.getTabName().equals(viewName)
```

So:

- `getTabName()` must be **stable** and **URL-friendly**.
- Do not use translated captions for `getTabName()`.
- Prefer constants like `"users"`, `"categories"`, `"approvals"`.

This project often uses view-name constants (e.g. `StatsView.VIEW_NAME`) or i18n keys (not translated strings) as the stable identifiers.

---

## Step 5: Use it from a top-level view (Admin example + tab validation)

`AdminView` uses the same core pattern:

- Create `CategoryManagementView` and `UserManagementView` (both implement `TabView`)
- Add them to `TabNavigator`
- Default to `categories` when parameters are empty

It also demonstrates something useful: **tab-level validation feedback**.

`AdminView` registers a tab change listener:

- If the Users tab has “unsaved changes” style → show a warning marker on the Users tab
- Else clear the marker

Conceptually:

```java
tabNavigator.addViewChangeListener(event -> {
  if (usersHasUnsavedChanges()) {
    tabNavigator.setComponentError(users, "You have unsaved changes");
  } else {
    tabNavigator.clearComponentError(users);
  }
});
```

This is a nice way to signal state at the navigation level, without inventing a custom tab bar.

---

## Step 6: Handle unknown tabs gracefully

Deep links are great… until someone types a bad URL.

If `TabNavigator.navigate(params)` can’t find a tab with that name, it:

1. Navigates the app `Navigator` to an error view: `error/<attempted>`
2. Resets the fragment to show what was attempted

That means `#!admin/not-a-real-tab` ends up in a consistent error UI.

This is important because it keeps *Layer 2* errors visible within *Layer 1*’s error handling.

---

## Common pitfalls (and how to avoid them)

- **Default tab isn’t actually added**
  - Make sure your “defaultTab” exists for all roles/users that can reach the view.

- **Using captions as identifiers**
  - Captions change with locale and UX text tweaks; identifiers should not.

- **Infinite navigation loops**
  - Always update the fragment with `setUriFragment(..., false)` from tab selection.

- **Spaces / slashes in tab names**
  - Keep `getTabName()` URL-segment safe.

---

## When to use this pattern

Use `Navigator + TabNavigator` when:

- you need deep-linkable sub-pages inside a view (tabs)
- you want browser back/forward to work in a predictable way
- you don’t want to explode your app-level Navigator with lots of “sub-views”

It’s not the only solution, but it’s a solid, real-world compromise for Vaadin 8 apps.
