# How to Test Vaadin 8 Charts with TestBench

This guide shows how to write **end‑to‑end tests for Vaadin 8 Charts** using **Vaadin TestBench**. It is based on the patterns in this project, especially the `AbstractViewTest` base class and the `StatsViewIT` integration tests.

The same ideas work for any Vaadin 8 application that uses Vaadin Charts.

---

## 1. Start from a Solid TestBench Base Class

A good end‑to‑end test starts with a reusable **base class** that takes care of:

- WebDriver setup (headless Chrome, window size, CI options).
- Opening the application under test.
- Waiting for the Vaadin UI to finish loading.

In this project, [vaadincreate-ui/src/test/java/org/vaadin/tatu/vaadincreate/AbstractViewTest.java](vaadincreate-ui/src/test/java/org/vaadin/tatu/vaadincreate/AbstractViewTest.java) provides this foundation:

```java
public abstract class AbstractViewTest extends TestBenchTestCase {

    @BeforeClass
    public static void setupClass() {
        WebDriverManager.chromedriver().setup();
    }

    @Before
    public void setup() {
        ChromeOptions options = new ChromeOptions();
        options.addArguments("--headless=new", "--window-size=1280,900");
        setDriver(TestBench.createDriver(new ChromeDriver(options)));

        getDriver().get(getURL(""));
        waitForAppLoaded();
    }

    public void waitForAppLoaded() {
        waitForElementPresent(
                By.id("org.vaadin.tatu.vaadincreate.VaadinCreateWidgetSet"));
    }
}
```

**Pro tips:**

- **Centralize WebDriver config** (headless, window size, CI flags) in one place.
- Always **wait for the widgetset / UI to be loaded** before touching charts.
- Put generic helpers (waiting, URL building, logging) in the base class so individual tests stay focused on chart behavior.

---

## 2. Navigate to the Chart View and Log In

Each chart test should first:

1. Open the correct view.
2. Log in as a user who can see the charts.
3. Clean up (log out) when the test finishes.

The stats view tests do this by overriding `setup()` and using helper methods from the base class:

```java
public class StatsViewIT extends AbstractViewTest {

    @Override
    public void setup() {
        super.setup();
        open("#!" + StatsView.VIEW_NAME);
        login("Admin", "admin");
    }

    @After
    public void cleanup() {
        logout();
    }
}
```

**Pro tips:**

- Use a **single `login(user, pass)` helper** in the base class rather than repeating form‑filling in every test.
- After login, wait for a stable **app shell element** (for example a root layout with class `applayout`) before continuing.
- Log out in an `@After` method so tests are **independent** and can run in any order.

---

## 3. Verifying Chart Content with `ChartElement`

Vaadin TestBench exposes Vaadin Charts via `ChartElement` introduced in Vaadin 8.30.0 [extended maintenance](https://vaadin.com/maintenance) build, which provides convenient accessors for titles, axis labels and data labels.

A typical content test looks like this (simplified from `availabilityChartContent`):

```java
@Test
public void availabilityChartContent() {
    // Wait until the view has finished loading its data
    waitForElementPresent(By.className("loaded"));

    ChartElement chart = $(ChartElement.class).id("availability-chart");

    // Title
    assertEquals("Saatavuustiedot", chart.getTitle());

    // Y axis
    var yAxisTitles = chart.getYAxisTitles();
    assertEquals(1, yAxisTitles.size());
    assertEquals("Määrä", yAxisTitles.get(0));

    var yAxisLabels = chart.getYAxisLabels(0);
    assertEquals("0", yAxisLabels.get(0));

    // X axis
    var xAxisLabels = chart.getXAxisLabels();
    assertEquals(3, xAxisLabels.size());
}
```

**Pro tips:**

- Give each chart a **stable `id`** in the UI (for example `availability-chart`, `price-chart`). This makes `$(ChartElement.class).id("...")` robust.
- Introduce a simple **"loaded" flag** in the view (for example a CSS class on the root layout) once chart data is ready, and wait for it in the test.
- Prefer verifying **titles and labels** instead of exact series values; chart rendering may vary slightly across environments, but labels are stable.

---

## 4. Testing Chart Accessibility and Keyboard Support

Charts are often visually rich but can be hard to use with assistive technologies. The stats tests show how to validate:

> Note: Vaadin 8 Charts is **not accessible by default**. This project includes a custom extension that adds missing roles, ARIA attributes and keyboard handlers to the chart container and controls, and the assertions in this section specifically verify that those accessibility patches behave as intended.

- Focusability (`tabindex`).
- Descriptive `aria-label` text.
- Highcharts menu button roles and keyboard behavior.
- Legend items that can be toggled with keyboard.

A condensed example for a single chart:

```java
@Test
public void priceChartAccessibility() {
    waitForElementPresent(By.className("loaded"));

    ChartElement chart = $(ChartElement.class).id("price-chart");
    assertEquals("0", chart.getAttribute("tabindex"));
    assertTrue(chart.getAttribute("aria-label").contains("Hinnat"));

    // Wait until accessibility patches are applied
    waitUntil(driver -> chart
            .findElement(By.className("highcharts-button"))
            .getAttribute("role") != null);

    WebElement button = chart.getMenuButton();
    assertEquals("button", button.getAttribute("role"));
    assertEquals("0", button.getAttribute("tabindex"));

    // Keyboard opens the export menu
    button.sendKeys(Keys.SPACE);
    WebElement menu = chart.getMenuOverlay();
    assertTrue(menu.isDisplayed());
}
```

The category chart tests go further by toggling legend items with keyboard and asserting that:

- Series visibility changes (using `getSeries()` and the `visibility` attribute).
- The chart `aria-label` is updated to reflect visible series, or marked as empty.

**Pro tips:**

- Add **explicit roles and ARIA attributes** to the chart container and interactive controls in the UI code, then assert them here.
- Use **`waitUntil` on DOM attributes** (for example `role`, `aria-live`) when accessibility patches are applied asynchronously.
- When testing keyboard behavior, use `Keys.TAB`, `Keys.SPACE` and `Keys.ESCAPE` to emulate real usage rather than calling JavaScript directly.

---

## 5. Visual Regression Testing for Charts

Visual regression tests help catch layout and styling regressions that are hard to express as simple assertions. TestBench supports screenshot comparisons via `compareScreen`.

The stats tests include an optional visual test:

```java
@Test
public void visual() throws IOException {
    if (visualTests()) {
        waitForElementPresent(By.className("loaded"));
        // Charts animate; wait a bit for them to stabilize
        wait(Duration.ofSeconds(1));

        assertTrue($(UIElement.class).first().compareScreen("stats.png"));
    }
}
```

In the base class, `visualTests()` returns `true` by default but can be overridden or controlled via a system property if you want to disable visual checks in some environments.

**Pro tips:**

- Always **wait for chart animations to finish** before capturing a screenshot; a short fixed wait is often sufficient.
- Use a **tolerant comparison** (`Parameters.setScreenshotComparisonTolerance`) and a small number of retries to reduce flakiness.
- Store reference images (for example `stats.png`) under a dedicated folder so they are easy to review and update.

---

## 6. Automated Accessibility Audits with axe-core

Beyond hand‑written assertions, you can run an automated accessibility audit on the chart view using axe‑core and Selenium.

The stats tests use `AxeBuilder` to scan the current page:

```java
@Test
public void accessibility() {
    waitForElementPresent(By.className("loaded"));

    ChartElement chart = $(ChartElement.class).id("price-chart");
    chart.getMenuButton().click();

    AxeBuilder axeBuilder = new AxeBuilder();
    axeBuilder.exclude(".v-tooltip"); // ignore transient tooltips

    Results axeResults = axeBuilder.analyze(driver);
    logViolations(axeResults);
    assertTrue(axeResults.violationFree());
}
```

The base class provides a `logViolations(Results)` helper that logs each violation, affected node, and help text.

**Pro tips:**

- Exclude **transient elements** (tooltips, loading spinners) that are not relevant to the core chart accessibility.
- Keep the **log output rich enough** that fixing violations does not require rerunning the test just to see details.
- Combine axe‑core with your **manual ARIA and keyboard tests**; they cover different kinds of problems.

---

## 7. General Pro Tips for Vaadin 8 Chart E2E Tests

Putting it all together, here are some general recommendations when testing Vaadin Charts with TestBench in Vaadin 8:

- **Use a base test class** (like `AbstractViewTest`) to:
  - Configure WebDriver and test timeouts.
  - Provide helpers for opening the app, logging in and logging out.
  - Centralize waiting utilities (widgetset loaded, element present/visible).

- **Give charts stable identifiers**:
  - Set `id` attributes in the UI code for each chart component.
  - Use those IDs in tests via `$(ChartElement.class).id("...")`.

- **Wait explicitly for readiness**:
  - Add a simple "loaded" marker (for example a class on the main layout) once the view has bound data and rendered charts.
  - Combine this with a short delay when animations are involved.

- **Assert what users actually see**:
  - Check titles, axis labels, data labels and legend text.
  - For accessibility, validate `tabindex`, roles, `aria-label` and `aria-live`.

- **Test interactions, not internals**:
  - Use keyboard events and mouse clicks on chart controls (export menu, legend) to mimic real usage.
  - Verify focus moves as expected and the series visibility and descriptions are updated.

- **Layer your checks**:
  - Start with **content assertions** (titles and labels).
  - Add **accessibility checks** (ARIA, keyboard, axe‑core).
  - Add **visual regression** tests where layout and styling are critical.

Following these patterns, you can build a **comprehensive, maintainable test suite** for Vaadin 8 chart views that covers functionality, accessibility and visual quality without brittle or overly complex test code.
