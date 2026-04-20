# How to Use OpenTelemetry in a Vaadin 8 Application

This project uses OpenTelemetry to track user actions, navigation and errors in a Vaadin 8 UI. Telemetry is centralized in a small utility class and then called from views, forms and the servlet.

This guide shows how it works in the `vaadincreate-ui` module and how you can apply the same pattern in your own Vaadin 8 projects.

---

## 1. Add the OpenTelemetry API dependency

The UI module only depends on the OpenTelemetry API; exporters and SDK configuration are handled outside this module (for example by the Java agent or server configuration).

In your Vaadin 8 WAR `pom.xml`:

```xml
<dependency>
    <groupId>io.opentelemetry</groupId>
    <artifactId>opentelemetry-api</artifactId>
    <version>1.39.0</version>
</dependency>
```

Java 21 is used in this project, but the pattern works with earlier Java versions as long as your OpenTelemetry setup supports them.

---

## 2. Central Telemetry helper

All UI code calls a single helper: `org.vaadin.tatu.vaadincreate.observability.Telemetry`.

The core idea:

- Obtain a `Tracer` from `GlobalOpenTelemetry`.
- Reuse the current span when one exists (`Span.current()`), otherwise create a short, self-contained span.
- Attach semantic attributes and events so traces are easy to query.

Simplified version of `Telemetry`:

```java
package org.vaadin.tatu.vaadincreate.observability;

import java.util.Objects;

import org.jspecify.annotations.Nullable;
import org.vaadin.tatu.vaadincreate.backend.data.AbstractEntity;

import com.vaadin.ui.ComponentContainer;

import io.opentelemetry.api.GlobalOpenTelemetry;
import io.opentelemetry.api.common.AttributeKey;
import io.opentelemetry.api.common.Attributes;
import io.opentelemetry.api.trace.Span;
import io.opentelemetry.api.trace.StatusCode;
import io.opentelemetry.api.trace.Tracer;
import io.opentelemetry.context.Context;

public final class Telemetry {
    private static final Tracer tracer = GlobalOpenTelemetry
            .getTracer("vaadincreate");

    private Telemetry() {
    }

    private static Span start(String name) {
        return tracer.spanBuilder(name)
                .setParent(Context.current())
                .startSpan();
    }

    public static void openedItem(AbstractEntity item) {
        Objects.requireNonNull(item, "Item cannot be null");
        item(item, "opened");
    }

    public static void saveItem(AbstractEntity item) {
        Objects.requireNonNull(item, "Item cannot be null");
        item(item, "saved");
    }

    public static void deleteItem(AbstractEntity item) {
        Objects.requireNonNull(item, "Item cannot be null");
        item(item, "deleted");
    }

    private static void item(AbstractEntity item, String action) {
        Span span = Span.current();
        boolean started = false;
        if (!span.getSpanContext().isValid()) {
            span = start("item." + action);
            started = true;
        }
        try {
            int id = item.getId() != null ? item.getId() : -1;
            span.setAttribute("item.type", item.getClass().getSimpleName());
            span.setAttribute("item.action", action);
            span.setAttribute("item.id", String.valueOf(id));
            span.addEvent(action.toUpperCase(),
                    Attributes.of(AttributeKey.stringKey("item.id"),
                            String.valueOf(id),
                            AttributeKey.stringKey("item.type"),
                            item.getClass().getSimpleName()));
            span.setStatus(StatusCode.OK);
        } finally {
            if (started) {
                span.end();
            }
        }
    }

    public static void entered(@Nullable ComponentContainer oldView,
            @Nullable ComponentContainer newView) {
        Span span = Span.current();
        boolean started = false;
        if (!span.getSpanContext().isValid()) {
            span = start("view.open");
            started = true;
        }
        try {
            span.setAttribute("view.action", "enter");
            span.setAttribute("view.from",
                    oldView != null ? oldView.getClass().getSimpleName()
                            : "none");
            span.setAttribute("view.to",
                    newView != null ? newView.getClass().getSimpleName()
                            : "unknown");
            span.addEvent("ENTERED",
                    Attributes.of(AttributeKey.stringKey("view.from"),
                            oldView != null ? oldView.getClass().getSimpleName()
                                    : "none",
                            AttributeKey.stringKey("view.to"),
                            newView != null ? newView.getClass().getSimpleName()
                                    : "unknown"));
            span.setStatus(StatusCode.OK);
        } finally {
            if (started) {
                span.end();
            }
        }
    }

    public static void exception(Throwable exception) {
        Objects.requireNonNull(exception, "Exception cannot be null");
        Span span = Span.current();
        boolean started = false;
        if (!span.getSpanContext().isValid()) {
            span = start("exception");
            started = true;
        }
        try {
            span.recordException(exception);
            span.setAttribute("exception.type",
                    exception.getClass().getSimpleName());
            span.setAttribute("error", true);
            span.addEvent("EXCEPTION");
            span.setStatus(StatusCode.ERROR, exception.getMessage());
        } finally {
            if (started) {
                span.end();
            }
        }
    }
}
```

Key points:

- If there is already an active span (for example created by servlet or server instrumentation), all events are attached to that span.
- If there is no active span, a short span is created, used and immediately ended.
- Events are enriched with attributes like `item.type`, `item.id`, `view.from`, `view.to`, and `exception.type`.

![OpenTelemetry span and trace flow](images/diagrams/svg/opentelemetry-span-trace-flow.svg)

*Figure: Telemetry helper lifecycle and resulting trace structure for user actions, navigation, and exception correlation.*

---

## 3. Tracking CRUD actions in Vaadin views

The `BooksView` uses telemetry to record saves and deletes when the backing presenter has successfully completed the operation.

Example from `BooksView`:

```java
import org.vaadin.tatu.vaadincreate.observability.Telemetry;

private void onFormSave(SaveEvent saveEvent) {
    var product = saveEvent.getProduct();
    if (product == null) {
        return;
    }
    if (!presenter.validateCategories(product.getCategory())) {
        form.resetChanges();
        return;
    }
    presenter.saveProduct(product);
    Telemetry.saveItem(product);
}

private void onFormDelete(DeleteEvent deleteEvent) {
    var product = deleteEvent.getProduct();
    if (product == null) {
        return;
    }
    presenter.deleteProduct(product);
    form.showForm(false);
    Telemetry.deleteItem(product);
}
```

Guidelines:

- Call `Telemetry.saveItem` only after a successful save.
- Call `Telemetry.deleteItem` after a successful delete.
- Make sure your entities extend `AbstractEntity` and provide an `id` to get meaningful telemetry.

You can apply the same pattern in other CRUD views: call the appropriate telemetry method right after committing the change.

---

## 4. Tracking when forms are opened

When a form is populated with an entity, you can log an "opened" event. In `UserForm` this happens whenever a user is loaded into the form:

```java
import org.vaadin.tatu.vaadincreate.observability.Telemetry;

public void populate(User user) {
    this.user = user;
    binder.readBean(user);
    password2.setValue(user.getPasswd());
    setEnabled(true);
    username.focus();
    role.setEnabled(!Utils.getCurrentUserOrThrow().equals(user));

    Telemetry.openedItem(user);
}
```

This produces events with `item.action = "opened"` and `item.type = "User"`, which you can use to understand how often different entity types are viewed.

---

## 5. Tracking navigation between Vaadin views

Navigation is tracked in `AppLayout` by listening to view changes in the `Navigator` and calling `Telemetry.entered`:

```java
import com.vaadin.navigator.Navigator;
import com.vaadin.navigator.ViewChangeListener;
import com.vaadin.ui.ComponentContainer;
import org.vaadin.tatu.vaadincreate.observability.Telemetry;

Navigator nav = new Navigator(UI.getCurrent(), content);

nav.addViewChangeListener(new ViewChangeListener() {
    @Override
    public void afterViewChange(ViewChangeEvent event) {
        String viewName = event.getViewName();
        if (viewName.isEmpty()) {
            viewName = "about";
        }
        menuItems.clearSelected();
        menuItems.setSelected(viewName);
        logger.info("User '{}' navigated to view '{}'", getUserName(),
                viewName);

        Telemetry.entered(
                (ComponentContainer) event.getOldView(),
                (ComponentContainer) event.getNewView());
    }

    @Override
    public boolean beforeViewChange(ViewChangeEvent event) {
        var view = event.getNewView();
        return hasAccessToView(view.getClass());
    }
});
```

This results in spans with:

- `view.action = "enter"`
- `view.from` = simple name of the previous view (or `"none"`)
- `view.to` = simple name of the new view (or `"unknown"`)

This is useful for building navigation funnels and understanding typical user flows.

---

## 6. Recording exceptions from the servlet

The custom Vaadin servlet catches uncaught exceptions and forwards them to telemetry via `Telemetry.exception`.

Excerpt from `Servlet`:

```java
import com.vaadin.server.ErrorEvent;
import org.vaadin.tatu.vaadincreate.observability.Telemetry;

@Override
public void error(ErrorEvent errorEvent) {
    Throwable throwable = errorEvent.getThrowable();

    // Application-specific filtering omitted

    String id = formatId();
    String message = Utils.getRootCause(throwable).getMessage();

    session.getUIs().forEach(ui -> ui.access(() ->
            ((VaadinCreateUI) ui).showInternalError(message, id)));

    logger.error("Exception happened {}", id, throwable);

    Telemetry.exception(throwable);
}
```

`Telemetry.exception` will:

- Ensure there is a span (creating one named `"exception"` if needed).
- Call `span.recordException(exception)`.
- Set attributes like `exception.type` and `error = true`.
- Mark the span status as `ERROR` with the exception message.

This gives you a consistent way to see uncaught UI exceptions and correlate them with user actions and navigation.

---

## 7. Using this pattern in your own Vaadin 8 app

To adopt this approach in another Vaadin 8 project:

1. **Add the dependency**: Include `opentelemetry-api` in your UI WAR `pom.xml`.
2. **Create a `Telemetry` helper**: Copy or adapt the helper class so it uses your own tracer name (for example `"myapp-ui"`).
3. **Instrument CRUD flows**: After successful saves/deletes of entities extending your base `AbstractEntity`, call `Telemetry.saveItem` / `Telemetry.deleteItem`.
4. **Instrument form opening**: When a form loads an entity, call `Telemetry.openedItem`.
5. **Instrument navigation**: Add a `ViewChangeListener` and call `Telemetry.entered` in `afterViewChange`.
6. **Instrument global errors**: In your Vaadin servlet’s `error` handler, call `Telemetry.exception` for any unhandled exceptions.
7. **Configure exporters**: Run your application with an OpenTelemetry Java agent or manually configure the SDK and exporters so spans go to your backend of choice (e.g. OTLP collector, Jaeger, Zipkin).

With these pieces in place, you get end-to-end traces for key user actions in a Vaadin 8 UI with minimal code scattered across views, forms and the servlet.

Want to know what to do with the results? Read this article next: [How to Optimize Paged Queries for a Vaadin 8 Grid](https://github.com/TatuLund/vaadin-create23/wiki/How-to-Optimize-Paged-Queries-for-a-Vaadin-8-Grid)
