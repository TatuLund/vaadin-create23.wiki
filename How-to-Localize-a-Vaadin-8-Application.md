# How to Localize a Vaadin 8 Application

This project contains a small i18n layer for Vaadin 8 that closely resembles the built‑in I18N mechanism in newer Vaadin versions (Flow). The API is intentionally similar – you work with a central `I18NProvider`, key constants, and a `getTranslation(…)` helper – which makes migrating to a newer Vaadin version much easier later.

This guide explains the pieces in the `vaadincreate-ui` module and how to reuse the same pattern in your own Vaadin 8 applications.

---

## 1. Building blocks in the i18n package

The i18n support lives in `org.vaadin.tatu.vaadincreate.i18n`:

- `I18n` – central place for translation keys as `public static final String` constants, grouped into nested classes (`Books`, `Login`, `Stats`, etc.).
- `HasI18N` – mixin interface for any Vaadin component or view that wants easy access to translations.
- `I18NProvider` – SPI style interface similar to Vaadin Flow’s `I18NProvider`, including a static `get()` and locale resolution helpers.
- `DefaultI18NProvider` – concrete implementation backed by Java `ResourceBundle`s (e.g. `translate_en.properties`, `translate_fi.properties`, …).

### I18n: type‑safe keys

Instead of scattering string keys across the code base, keys are defined once in `I18n`:

```java
public final class I18n {

    public static final String AVAILABILITY = "availability";
    public static final String IN_STOCK = "in-stock";
    public static final String PRICE = "price";
    public static final String PRODUCT_NAME = "product-name";
    public static final String USERNAME = "username";
    public static final String PASSWORD = "password";

    public static final class Books {
        public static final String FILTER = "filter";
        public static final String NO_MATCHES = "no-matches";
        public static final String CLEAR_TEXT = "clear-text";
        // ...
    }

    public static final class Login {
        public static final String LOGIN_BUTTON = "login-button";
        public static final String LOGIN_FAILED = "login-failed";
        public static final String LOGIN_FAILED_DESC = "login-failed-desc";
        public static final String HINT = "hint";
        // ...
    }

    // Other nested classes: Stats, About, User, Category, ...
}
```

Using constants instead of raw strings is very similar to how you would centralize keys for Flow’s i18n.

### HasI18N: `getTranslation(…)` on any component

`HasI18N` is a mixin interface that any Vaadin `Component` can implement:

```java
public interface HasI18N extends Component {

    default String getTranslation(String key, Object... params) {
        return I18NProvider.get().getTranslation(
                key, I18NProvider.getCurrentSupportedLocale(), params);
    }
}
```

- The API mirrors Flow’s `I18NProvider#getTranslation(String, Locale, Object...)` but hides the locale lookup.
- Any component implementing `HasI18N` can simply call `getTranslation(I18n.Login.LOGIN_BUTTON)` instead of manually handling bundles or locales.

### I18NProvider: central translation service

The provider interface mirrors the idea from newer Vaadin versions:

```java
public interface I18NProvider extends Serializable {

    static I18NProvider get() {
        return DefaultI18NProvider.getInstance();
    }

    String getTranslation(String key, Locale locale, Object... params);

    List<Locale> getLocales();

    static Locale getCurrentSupportedLocale() {
        return getSupportedLocale(
                VaadinSession.getCurrent().getLocale().getLanguage())
                .orElse(DefaultI18NProvider.LOCALE_EN);
    }

    @Nullable
    static Locale fetchLocaleFromCookie() { /* uses "language" cookie */ }
}
```

- `get()` returns the singleton provider (similar to Flow’s application‑wide I18N provider).
- `getLocales()` returns the supported locales.
- `getCurrentSupportedLocale()` maps the current Vaadin session locale to one of the supported ones.
- `fetchLocaleFromCookie()` optionally reads a stored language preference from a cookie.

### DefaultI18NProvider: backed by ResourceBundle

The default implementation uses standard Java `ResourceBundle`s:

```java
public class DefaultI18NProvider implements I18NProvider {

    private static final String BUNDLE_PREFIX = "translate";

    public static final Locale LOCALE_FI = Locale.of("fi", "FI");
    public static final Locale LOCALE_EN = Locale.UK;
    public static final Locale LOCALE_DE = Locale.GERMANY;
    public static final Locale LOCALE_SV = Locale.of("sv", "SE");

    public static final List<Locale> locales = Collections.unmodifiableList(
            Arrays.asList(LOCALE_FI, LOCALE_EN, LOCALE_DE, LOCALE_SV));

    @Override
    public List<Locale> getLocales() {
        return locales;
    }

    @Override
    public String getTranslation(String key, Locale locale, Object... params) {
        ResourceBundle bundle = ResourceBundle.getBundle(BUNDLE_PREFIX,
                locales.contains(locale) ? locale : LOCALE_EN);
        String value = bundle.getString(key); // logs and falls back if missing
        if (params.length > 0) {
            value = MessageFormat.format(value, params);
        }
        return value;
    }
}
```

To add or update translations you simply edit the `translate_*.properties` files, just like with Vaadin Flow.

---

## 2. Using translations in views and components

The rest of the `vaadincreate-ui` module uses this API pervasively by:

- Implementing `HasI18N` on views and custom components.
- Calling `getTranslation(…)` with keys from `I18n`.

### Example: localizing the login view

`LoginView` is a composite that implements `HasI18N` and uses translation keys everywhere:

```java
public class LoginView extends Composite implements HasI18N {

    final TextField usernameField = new TextField(
            getTranslation(I18n.USERNAME));
    final PasswordField passwordField = new PasswordField(
            getTranslation(I18n.PASSWORD));
    final Button login = new Button(
            getTranslation(I18n.Login.LOGIN_BUTTON));

    public LoginView(I18NProvider provider) {
        // Later, captions and placeholders are refreshed when locale changes
        usernameField.setPlaceholder(getTranslation(I18n.USERNAME));
        passwordField.setPlaceholder(getTranslation(I18n.PASSWORD));
        login.setCaption(getTranslation(I18n.Login.LOGIN_BUTTON));

        // Informational text
        Label heading = new Label(getTranslation(I18n.Login.LOGIN_INFO));
        Label info = new Label(
                getTranslation(I18n.Login.LOGIN_INFO_TEXT));
        // ... build layout
    }
}
```

Error messages and notifications also go through `getTranslation`:

```java
Notification.show(getTranslation(I18n.Login.LOGIN_FAILED),
        getTranslation(I18n.Login.LOGIN_FAILED_DESC),
        Type.ERROR_MESSAGE);
```

This is structurally very close to how you would implement a Flow view using an injected `I18NProvider` and key constants.

### Example: localized grid headers

`BookGrid` is a custom grid that implements `HasI18N` and derives column captions from `I18n` keys:

```java
public class BookGrid extends Grid<Product>
        implements HasI18N, HasAttributes<BookGrid> {

    public BookGrid() {
        addColumn(Product::getName)
                .setCaption(getTranslation(I18n.PRODUCT_NAME));
        addColumn(Product::getPrice)
                .setCaption(getTranslation(I18n.PRICE));
        addColumn(Product::getInStock)
                .setCaption(getTranslation(I18n.IN_STOCK));
        addColumn(Product::getCategoriesAsString)
                .setCaption(getTranslation(I18n.CATEGORIES));
    }
}
```

When the locale changes, a refresh can update these captions by calling `getTranslation` again.

### Example: localized error view

The custom error view uses `HasI18N` in the same way:

```java
public class ErrorView extends VerticalLayout implements View, HasI18N {

    public ErrorView() {
        Label header = new Label(
                getTranslation(I18n.Error.VIEW_NOT_FOUND));
        Label description = new Label();
        description.setValue(getTranslation(I18n.Error.NOT_FOUND_DESC,
                attemptedPath));
        // ...
    }
}
```

Parameterized translations use `MessageFormat` syntax in the bundle values.

---

## 3. Locale selection: session and language cookie

The current locale is resolved similarly to how modern Vaadin apps do it:

- `VaadinSession.getCurrent().getLocale()` provides a base locale.
- `I18NProvider.getCurrentSupportedLocale()` maps that to one of the supported locales.
- `I18NProvider.fetchLocaleFromCookie()` can override using a `language` cookie.

The UI integrates this through a `LanguageSelect` component:

```java
public class LanguageSelect extends ComboBox<Locale> implements HasI18N {

    public LanguageSelect() {
        setItems(DefaultI18NProvider.locales);
        setCaption(getTranslation(I18n.Select.LANGUAGE));
        setItemCaptionGenerator(locale -> locale.getDisplayName(locale));

        addValueChangeListener(event -> {
            Locale selected = event.getValue();
            VaadinSession.getCurrent().setLocale(selected);
            // Optionally persist to cookie using CookieUtils
        });
    }
}
```

This matches closely how you would expose `getLocales()` and a language selection UI in a Flow app.

---

## 4. How this maps to newer Vaadin versions

Because the API mirrors Vaadin Flow’s I18N support, migration is straightforward:

- `I18NProvider` here plays the same role as Flow’s global `I18NProvider` bean.
- `I18n` key constants are directly reusable; only the bundle prefix or package may change.
- Calls to `getTranslation(I18n.SOME_KEY, params…)` can be migrated to either:
  - An injected Flow `I18NProvider`, or
  - Flow’s component‑level helpers if you adopt a similar `HasI18N` mixin there.
- Resource bundles (`translate_xx.properties`) can be copied as‑is and wired into Flow’s `I18NProvider` implementation.

If you already follow this pattern in Vaadin 8, moving to a newer Vaadin version is mostly about wiring the provider into the new framework rather than rewriting all your localization calls.

---

## 5. Using this pattern in your own Vaadin 8 app

To adopt the same approach:

1. **Create an `I18n` keys class** with nested static classes for logical areas (Login, Books, Error, etc.).
2. **Implement an `I18NProvider`** that loads translations from `ResourceBundle`s and exposes `getLocales()`.
3. **Add `HasI18N`** as a mixin for your views and custom components so `getTranslation(…)` is always available.
4. **Replace hard‑coded strings** in captions, notifications, validators and tooltips with `getTranslation(I18n.….)` calls.
5. **Expose language selection** (e.g. a `ComboBox<Locale>`) and update both `VaadinSession` locale and, optionally, a cookie.
6. **Keep properties files in sync** with the keys in `I18n` to avoid missing translations.

Following these steps gives you a structured, Vaadin‑friendly localization layer in Vaadin 8 that feels very similar to newer Vaadin versions and keeps your future migration cost low.