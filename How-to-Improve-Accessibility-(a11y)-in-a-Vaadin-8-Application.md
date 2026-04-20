# How to Improve Accessibility (a11y) in a Vaadin 8 Application

Vaadin 8 components come with built‑in accessibility support, but designing a fully accessible application requires a few extra patterns and small adjustments. This document shows how this project uses a lightweight AttributeExtension and HasAttributes mixin to fine‑tune accessibility on top of the standard Vaadin 8 features.

---

## 1. The idea: attach HTML attributes from server‑side Java

Some accessibility tweaks require adding or changing HTML attributes on the actual DOM elements that Vaadin renders (for example `role`, `aria-live`, `aria-label`, `tabindex`, or keyboard shortcut hints). Vaadin 8 does not expose all of these directly on every component.

The `vaadincreate-components` module provides a small JavaScript extension and a Java helper interface to fill this gap:

- `AttributeExtension` – low‑level extension that can set/remove arbitrary HTML attributes on a component’s root element.
- `AttributeExtension.HasAttributes<T>` – a mixin interface that exposes a simple, typed API (`setAttribute`, `setRole`, `setAriaLabel`, …) to your own components.

### AttributeExtension core

```java
@JavaScript("attributeextension/attribute_extension_connector.min.js")
public class AttributeExtension extends AbstractJavaScriptExtension {

    public void setAttribute(String attribute, String value) {
        AttributeExtensionState state = getState();
        state.attributes.put(attribute, value);
        state.removals.remove(attribute);
    }

    public void removeAttribute(String attribute) {
        AttributeExtensionState state = getState();
        state.attributes.remove(attribute);
        state.removals.add(attribute);
    }

    public static AttributeExtension of(AbstractComponent target) {
        return target.getExtensions().stream()
                .filter(AttributeExtension.class::isInstance)
                .map(AttributeExtension.class::cast)
                .findFirst()
                .orElseGet(() -> {
                    AttributeExtension ext = new AttributeExtension();
                    ext.extend(target);
                    return ext;
                });
    }

    public static class AriaAttributes {
        public static final String ROLE = "role";
        public static final String LABEL = "aria-label";
        public static final String DESCRIBEDBY = "aria-describedby";
        public static final String HIDDEN = "aria-hidden";
        public static final String LABELLEDBY = "aria-labelledby";
        public static final String KEYSHORTCUTS = "aria-keyshortcuts";
        public static final String LIVE = "aria-live";
        public static final String REQUIRED = "aria-required";
    }

    public static class AriaRoles {
        public static final String ALERT = "alert";
        public static final String FORM = "form";
        public static final String SEARCHBOX = "searchbox";
        public static final String REGION = "region";
        public static final String FIGURE = "figure";
        public static final String NAVIGATION = "navigation";
        public static final String MAIN = "main";
        public static final String BUTTON = "button";
        public static final String DIALOG = "dialog";
        public static final String GROUP = "group";
        public static final String LINK = "link";
    }

    public interface HasAttributes<T extends AbstractComponent> {

        private AttributeExtension getAttributeExtension() {
            return AttributeExtension.of((T) this);
        }

        default void setAttribute(String key, String value) {
            getAttributeExtension().setAttribute(key, value);
        }

        default void setAttribute(String key, boolean value) {
            setAttribute(key, String.valueOf(value));
        }

        default void setAttribute(String key, int value) {
            setAttribute(key, String.valueOf(value));
        }

        default void removeAttribute(String key) {
            getAttributeExtension().removeAttribute(key);
        }

        default void setRole(String role) {
            setAttribute(AriaAttributes.ROLE, role);
        }

        default void setAriaLabel(String label) {
            setAttribute(AriaAttributes.LABEL, label);
        }

        @Nullable
        default String getAttribute(String key) {
            return getAttributeExtension().getAttribute(key);
        }
    }
}
```

In the UI module, custom components and views implement `HasAttributes` and then call these helpers where extra accessibility metadata is needed.

---

## 2. Marking landmarks: menu, main content, dialogs, forms

![Accessibility landmarks and focus flow](images/diagrams/svg/accessibility-landmarks-focus-flow.svg)

*Figure: Landmark mapping and keyboard traversal order for predictable screen-reader and keyboard interaction.*

Screen‑reader users benefit from clear ARIA landmarks so they can jump directly to navigation, main content or dialogs.

### Application shell: navigation and main content

In `AppLayout`, the menu sidebar and main content get explicit ARIA roles:

```java
import static org.vaadin.tatu.vaadincreate.components.AttributeExtension.AriaAttributes;
import static org.vaadin.tatu.vaadincreate.components.AttributeExtension.AriaRoles;

// Side navigation region
menuLayout.setWidth(null);
menuLayout.setHeight("100%");
AttributeExtension.of(menuLayout).setAttribute(AriaAttributes.ROLE,
        AriaRoles.REGION);

// Main content area (later in the constructor)
AttributeExtension.of(content).setAttribute(AriaAttributes.ROLE,
        AriaRoles.MAIN);
```

This ensures assistive technologies recognize the menu as a region and the central view container as the main content.

### Login form as ARIA form landmark

The login form is tagged as a form with a human‑readable label:

```java
private Component buildLoginForm() {
    FormLayout loginForm = new FormLayout();
    loginForm.setSizeUndefined();

    AttributeExtension.of(loginForm).setAttribute(AriaAttributes.ROLE,
            AriaRoles.FORM);
    AttributeExtension.of(loginForm).setAttribute(AriaAttributes.LABEL,
            getTranslation(I18n.Login.LOGIN_BUTTON));

    // fields and button follow...
}
```

This makes it easy for screen‑reader users to find and identify the login area.

### Side panel as dialog

The sliding book editor side panel is exposed as a dialog with proper hidden state:

```java
public class SidePanel extends Composite implements HasAttributes<SidePanel> {

    private CssLayout layout = new CssLayout();

    public SidePanel() {
        layout.setId("book-form");
        layout.addStyleNames(VaadinCreateTheme.BOOKFORM,
                VaadinCreateTheme.BOOKFORM_WRAPPER);
        setRole(AriaRoles.DIALOG);
        setAriaLabel("side panel");
        setAttribute(AriaAttributes.HIDDEN, true);
        setCompositionRoot(layout);
    }

    public void show(boolean visible) {
        if (visible) {
            JavaScript.eval(
                    "document.getElementById('book-form').style.display='block';");
            getUI().runAfterRoundTrip(() -> {
                layout.addStyleName(
                        VaadinCreateTheme.BOOKFORM_WRAPPER_VISIBLE);
                setAttribute(AriaAttributes.HIDDEN, false);
            });
        } else {
            layout.removeStyleName(VaadinCreateTheme.BOOKFORM_WRAPPER_VISIBLE);
            setAttribute(AriaAttributes.HIDDEN, true);
            // hide from layout after animation
        }
    }
}
```

The combination of `role="dialog"` and `aria-hidden` tied to visibility helps assistive tools track when the dialog appears or disappears.

---

## 3. Making dynamic feedback understandable (`aria-live`, alerts)

Dynamic messages that appear after user actions should be announced without requiring focus changes.

### No‑matches message as an alert

The "no matches" info box in the book grid is implemented as an ARIA live region and alert:

```java
public class NoMatches extends Composite
        implements HasI18N, HasAttributes<NoMatches> {

    public NoMatches() {
        Label label = new Label(getTranslation(I18n.Books.NO_MATCHES));
        label.addStyleNames(VaadinCreateTheme.BOOKVIEW_NOMATCHES,
                ValoTheme.LABEL_FAILURE);

        // Announce when the component content becomes visible
        setAttribute(AriaAttributes.LIVE, "assertive");
        setRole(AriaRoles.ALERT);

        setCompositionRoot(label);
    }
}
```

With this, when the "no matches" view is shown, screen readers announce the message immediately.

---

## 4. Accessible custom inputs and search

When building composite fields or custom search components, you often need to:

- Provide good labels.
- Expose keyboard shortcuts.
- Disable unwanted browser features like autocomplete.
- Hint correct input type for virtual keyboards.

### Filter field with ARIA searchbox and keyboard shortcut

`FilterField` is a custom text field used to filter books. It enhances accessibility like this:

```java
public class FilterField extends TextField
        implements HasI18N, HasAttributes<FilterField> {

    public FilterField() {
        setId("filter-field");
        setStyleName(VaadinCreateTheme.BOOKVIEW_FILTER);
        addStyleName(ValoTheme.TEXTFIELD_INLINE_ICON);
        setPlaceholder(getTranslation(I18n.Books.FILTER));
        setDescription(getTranslation(I18n.Books.FILTER));
        setIcon(VaadinIcons.SEARCH);

        ResetButtonForTextField.of(this)
                .setButtonLabel(getTranslation(I18n.Books.CLEAR_TEXT));

        setAttribute("autocomplete", "off");
        setAttribute(AriaAttributes.KEYSHORTCUTS, "Control+F");
        setRole(AriaRoles.SEARCHBOX);
        setShortcut();
    }
}
```

Here `aria-keyshortcuts="Control+F"` documents the keyboard shortcut for assistive tools, and `role="searchbox"` clarifies the purpose of the field.

### Numeric input hint

`NumberField` wraps a `TextField` but marks the internal input as numeric so mobile users get an appropriate keyboard:

```java
static class Input extends TextField implements HasAttributes<Input> {

    public Input() {
        // Mark the stock count field as numeric.
        // This affects the virtual keyboard shown on mobile devices.
        setAttribute("type", "number");
    }
}
```

Additionally, when the outer field’s caption changes, it updates `aria-label` on the internal text field:

```java
@Override
public void setCaption(@Nullable String caption) {
    super.setCaption(caption);
    if (caption != null) {
        textField.setAriaLabel(caption);
    } else {
        textField.removeAttribute(AriaAttributes.LABEL);
    }
    removeAttribute(AriaAttributes.LABELLEDBY);
}
```

This keeps the accessible name in sync with the visual label.

---

## 5. Making interactive charts focusable and screen‑reader friendly

Charts are visually rich but often poor from an accessibility standpoint by default. The project wraps Vaadin Charts into a `CustomChart` with focus and ARIA support.

```java
public static class CustomChart extends Chart
        implements HasAttributes<CustomChart>, Focusable, HasI18N {

    @Nullable
    ChartAccessibilityExtension a11y;
    private int tabIndex = -1;

    public CustomChart(ChartType type) {
        super(type);
        a11y = ChartAccessibilityExtension.of(this);
        a11y.setLegendsClickable(
                getTranslation(I18n.Stats.LEGEND_CLICKABLE));
        a11y.setContextMenu(getTranslation(I18n.Stats.CONTEXT_MENU));
        a11y.setMenuEntries(Arrays.asList(
                getTranslation(I18n.Stats.MENU_ENTRIES).split(",")));
        setTabIndex(0);          // reachable via keyboard
        setRole(AriaRoles.FIGURE);
    }

    @Override
    public int getTabIndex() {
        return tabIndex;
    }

    @Override
    public void setTabIndex(int tabIndex) {
        setAttribute("tabindex", tabIndex);
        this.tabIndex = tabIndex;
    }

    @Override
    public void drawChart() {
        super.drawChart();
        if (a11y != null) {
            a11y.applyPatches();
        }
    }
}
```

Key points:

- `tabindex="0"` makes the chart keyboard focusable.
- `role="figure"` describes the chart as a figure.
- `ChartAccessibilityExtension` patches the chart’s DOM to add more detailed descriptions (legend instructions, context menu entries, etc.).

---

## 6. Using this pattern in your own Vaadin 8 app

To adopt these techniques elsewhere:

1. **Add the AttributeExtension**: Include the `AttributeExtension` and `HasAttributes` helper in a shared components module and load its JavaScript connector.
2. **Implement `HasAttributes`** in your custom components: this gives them simple methods like `setRole`, `setAriaLabel`, and `setAttribute`.
3. **Define landmarks**: add `role="navigation"`, `role="main"`, `role="form"`, and `role="dialog"` on key layouts.
4. **Expose dynamic feedback**: use `aria-live` and `role="alert"` for status and error messages that appear after actions.
5. **Document shortcuts and purposes**: add `aria-keyshortcuts`, meaningful `aria-label`s and disable noisy browser features such as autocomplete where appropriate.
6. **Make complex widgets focusable**: give charts, side panels and other composites a `tabindex` and an appropriate ARIA role.

By layering these targeted attributes on top of Vaadin 8’s built‑in accessibility, you can make complex, data‑heavy UIs significantly more usable for keyboard and assistive‑technology users without rewriting your application structure.