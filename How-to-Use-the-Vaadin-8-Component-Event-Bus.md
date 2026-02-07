# How to Use the Vaadin 8 Component Event Bus

This guide shows how to use the **Vaadin 8 component event bus** to decouple reusable UI components from the views and presenters that use them.

The examples are based on the `UserForm`, `UserManagementView` and `UserManagementPresenter` in the `vaadincreate-ui` module, but the same pattern scales well to large business applications.

---

## 1. What Is the Vaadin Component Event Bus?

Every Vaadin 8 `Component` has an internal **event router**. You can:

- Define your own event type by extending `Component.Event`.
- Let other classes register listeners with `addListener(...)`.
- Call `fireEvent(...)` inside the component when something interesting happens.

Because events are **UI‑scoped** and travel along the component hierarchy, you can treat this as a lightweight **in‑UI event bus**:

- Components publish events without knowing who is listening.
- Views (or even the `UI`) subscribe to events without reaching into the component’s internals.

This is a powerful way to keep responsibilities separated in Vaadin 8.

---

## 2. Wrap Complex Components in a `Composite`

In this project, the user editing form is implemented as a `Composite`:

```java
@NullMarked
@SuppressWarnings({ "serial", "java:S2160" })
public class UserForm extends Composite implements HasI18N {

    private FormLayout form = new FormLayout();
    private BeanValidationBinder<User> binder =
            new BeanValidationBinder<>(User.class);
    // fields, binder setup, etc.

    public UserForm() {
        // build FormLayout, bind fields, configure validation
        setCompositionRoot(form);
    }

    // public API: populate, clear, commit, addFormChangedListener...
}
```

`Composite` lets `UserForm`:

- Hide the **concrete layout and individual fields** from callers.
- Expose only a **minimal, task‑focused API**: `populate(User)`, `clear()`, `commit()`, and events like `FormChangedEvent`.

Views and presenters interact with `UserForm` at the level of **"form as a whole"**, not at the level of individual text fields and binders.

---

## 3. Defining a Custom Form Event in `UserForm`

`UserForm` defines its own event and listener interface to signal when the form changes and whether it is valid.

First, the **event class** extends Vaadin 8's `Component.Event` base class:

```java
public static class FormChangedEvent extends Component.Event {

  private final boolean valid;

  public FormChangedEvent(Component source, boolean valid) {
    super(source);     // Component.Event wiring
    this.valid = valid;
  }

  public boolean isValid() {
    return valid;
  }
}
```

Next, the **listener interface** extends `ConnectorEventListener`, and a static `Method` reference is created using `ReflectTools.findMethod(...)`. This reflection-based pattern is the same one Vaadin 8 uses internally for its own component events:

```java
public interface FormChangedListener extends ConnectorEventListener {

  Method FORM_CHANGED_METHOD = ReflectTools.findMethod(
      FormChangedListener.class, "formChanged",
      FormChangedEvent.class);

  void formChanged(FormChangedEvent event);
}

public Registration addFormChangedListener(FormChangedListener listener) {
  return addListener(FormChangedEvent.class, listener,
      FormChangedListener.FORM_CHANGED_METHOD);
}
```

Inside the constructor, the form uses the binder to raise the event whenever any bound field changes:

```java
binder.addValueChangeListener(valueChange ->
        fireEvent(new FormChangedEvent(this, binder.isValid())));
```

Important points:

- `UserForm` never reaches out to the view or presenter.
- It just publishes a **semantic event**: "the form changed, and it is currently valid / invalid".

Any parent component can subscribe via `addFormChangedListener(...)`.

---

## 4. Subscribing from the View (and Keeping the Presenter Out)

`UserManagementView` owns an instance of `UserForm` and listens to its events to drive the button states and UI polling:

```java
public class UserManagementView extends VerticalLayout implements TabView {

    private final UserForm form;
    private final Button save = new Button(getTranslation(I18n.SAVE));
    private final Button delete = new Button(getTranslation(I18n.DELETE));
    private final Button cancel = new Button(getTranslation(I18n.CANCEL));

    public UserManagementView() {
        form = new UserForm();
        form.setEnabled(false);

        form.addFormChangedListener(changed -> {
            save.setEnabled(changed.isValid());
            cancel.setEnabled(true);
            addStyleName(VaadinCreateTheme.ADMINVIEW_USERFORM_CHANGES);
            Utils.startPolling();
        });

        // build layout, create header, buttons, etc.
    }
}
```

Here the responsibilities are clearly separated:

- **UserForm**
  - Knows about fields, validation, and when something has changed.
  - Emits `FormChangedEvent` on the component event bus.

- **UserManagementView**
  - Knows about **page‑level UI state**: which buttons to enable, when to start/stop polling, which CSS classes to set.
  - Subscribes to `FormChangedEvent` and reacts accordingly.

- **UserManagementPresenter**
  - Has no dependency on `UserForm` or its events.
  - Only deals with **backend operations** (update/remove users) and cross‑view events via the separate application `EventBus`.

Thanks to the component event bus, `UserForm` never needs a reference to `UserManagementView` or `UserManagementPresenter`. You can reuse the same form in another view or presenter by listening to the same `FormChangedEvent` there.

---

## 5. Why This Matters More in Bigger Apps

In a small demo, wiring a form directly to a presenter might seem simpler. But in larger Vaadin 8 applications, the event‑bus approach pays off:

- **Reusability**
  - The same `UserForm` can be used in multiple views (for example, an admin panel and a self‑service profile page) without changes.

- **Testability**
  - You can test `UserForm` in isolation by firing value changes and asserting event behavior.
  - Views and presenters can be tested by mocking the events they care about, without constructing full forms.

- **Clear boundaries**
  - Component → publishes semantic events about its own state.
  - View → orchestrates layout and screen‑level behavior.
  - Presenter / service layer → handles persistence, security and domain logic.

- **Easier refactoring**
  - As the app grows, you can move logic between views and presenters without touching component internals.

This is exactly the kind of pattern that keeps **big business UIs** maintainable over time.

---

## 6. Summary and Recommended Pattern

To apply this pattern in your own Vaadin 8 projects:

1. **Wrap complex widgets in a `Composite`**
   - Hide concrete layouts and fields.
   - Expose a small public API plus semantic events.

2. **Define component events for domain‑level changes**
   - Extend `Component.Event` for things like "form changed", "selection changed", "filter updated".
   - Provide `addXListener(...)` methods that use `addListener(...)` under the hood.

3. **Let views subscribe and react**
   - Views listen to component events to enable/disable buttons, change layouts, trigger polling, etc.
   - Avoid pushing that knowledge into the component itself.

4. **Keep presenters free of UI component details**
   - Presenters operate on domain objects and services, not on form fields.
   - Use a separate application‑level event bus (like the `EventBus` in this project) for cross‑view/backend events when needed.

Following this approach, you leverage Vaadin 8’s component event bus as a **UI‑scoped, type‑safe communication channel**, while keeping components reusable, views focused, and presenters cleanly separated from the view layer.