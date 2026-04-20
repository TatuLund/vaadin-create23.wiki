# How to Write a Custom Field That Works with Vaadin 8 Binder

If you have ever built a custom input component in Vaadin 8, you have probably hit this problem:

- The UI value changes.
- Binder does not notice.
- Validation behaves strangely.

This tutorial shows a practical pattern that works reliably with Vaadin 8 Binder, based on the NumberField implementation in this project.

## What Binder expects from your field

For Binder, a custom field must behave like a normal HasValue field.

At minimum, your component should:

1. Expose the correct model type (for example Integer).
2. Convert internal presentation value to model value.
3. Fire value change events from the custom field itself.
4. Implement getValue, setValue, and doSetValue consistently.
5. Return null on parse errors when you want required validation to fail.

If one of these is missing, Binder usually appears "partly working".

## Step 1: Use CustomField with the model type

Keep the field generic type equal to your Binder model type.

```java
public class NumberField extends CustomField<Integer> {

    private final TextField textField = new TextField();
    private Integer intValue;

    @Override
    protected TextField initContent() {
        return textField;
    }
}
```

Why this matters:

- Binder can bind directly without an extra withConverter layer.
- Your binding stays simple: forField(customField).bind("property").

## Step 2: Convert in the inner field listener

Most custom fields wrap an inner component such as TextField.
Do conversion in the inner listener, then store the model value.

```java
textField.addValueChangeListener(event -> {
    Result<Integer> result = converter.convertToModel(textField.getValue(), context);

    result.ifError(error -> {
        intValue = null;
        textField.setComponentError(new UserError("Cannot convert value to a number."));
    });

    result.ifOk(value -> {
        intValue = value;
        textField.setComponentError(null);
    });

    fireEvent(new ValueChangeEvent<>(this, intValue, event.isUserOriginated()));
});
```

Why this matters:

- Binder reacts to events fired by the outer custom field, not only by the inner TextField.
- Parse failures can be represented as null, which helps required validation.

## Step 3: Implement getValue, setValue, and doSetValue correctly

Use doSetValue for model-to-presentation updates.
Use getValue to return the current model value.

```java
@Override
protected void doSetValue(Integer value) {
    textField.setValue(converter.convertToPresentation(value, context));
}

@Override
public Integer getValue() {
    return intValue;
}

@Override
public void setValue(Integer value) {
    super.setValue(value == null ? 0 : value);
}
```

Guideline:

- Keep one clear source of truth for the model value.
- Avoid conversion logic scattered in multiple places.

## Step 4: Keep converter behavior strict and predictable

For number input, strict conversion avoids hidden locale bugs.

Useful converter rules:

- Parse integers only.
- Disable grouping separators.
- Decide how empty input maps (null or 0) and keep it consistent.

This project uses a StringToIntegerConverter customization that:

- Parses integer-only input.
- Maps converter null to 0 in normal conversion flow.

Then NumberField still sets intValue to null on explicit conversion errors, so Binder can fail required validation when needed.

## Step 5: Bind directly in Binder

When your custom field already produces the correct model type, binding is simple.

```java
binder.forField(stockCountField).bind("stockCount");
```

No extra Binder converter is needed here because the field itself handles conversion.

## Validation behavior: why null on error is important

If your bean property is required (for example with NotNull), returning null on invalid input allows Binder and Bean Validation to mark the field invalid in a standard way.

If you force fallback values like 0 for every invalid input, required validation may never trigger and bad user input can look valid.

## Common mistakes to avoid

1. Firing events only from the inner TextField.
2. Forgetting to implement doSetValue.
3. Returning stale data from getValue.
4. Swallowing parse errors and silently forcing a default value.
5. Mixing presentation and model state without a clear update flow.

## Minimal test checklist

Add focused tests that verify Binder-critical behavior:

1. Programmatic setValue updates getValue correctly.
2. User text input updates model value.
3. Invalid text sets error state and model value becomes null.
4. Value change events are fired and user-originated flag is preserved.
5. Null setValue handling is deterministic.

These tests are enough to catch most Binder integration bugs early.

## Final pattern you can reuse

If you remember only one thing, remember this:

- Convert inside inner component listener.
- Store model value in the custom field.
- Fire outer ValueChangeEvent.
- Keep getValue, setValue, doSetValue coherent.

That pattern gives you a custom field that behaves like a native Vaadin 8 field from Binder's point of view.

Want to know how to use new Binder features in Vaadin 8? Read this article next: [How To Use the Latest Vaadin 8 Binder Features](https://github.com/TatuLund/vaadin-create23/wiki/How-To-Use-the-Latest-Vaadin-8-Binder-Features)
