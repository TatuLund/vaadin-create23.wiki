# How to Build a Test Pyramid for Vaadin 8 Apps

This tutorial shows one practical way to build a **test pyramid** for a Vaadin 8 application.

The goal is simple:

- Keep feedback fast (most tests run in seconds).
- Still catch real-user issues (a small set of browser-driven end-to-end acceptance tests).
- Add “guardrail” tests (architecture and conventions) and a small set of approval tests (accessibility and visuals) where they pay off.

The examples and file references below match the techniques already used in this repository (JUnit 4, Mockito, Vaadin TestBench UI Unit Testing, TestBench + Selenium, ArchUnit, axe-core, screenshot comparisons).

---

## 1) Understand the pyramid (what goes where)

A good default for Vaadin 8 looks like this:

- **Unit tests** (most of your suite)
  - Fast, isolated, deterministic.
  - Test business rules, presenter logic, component behavior without a real server.
- **Integration tests** (a smaller layer)
  - Exercise real infrastructure boundaries (database, Hibernate, serialization, threading boundaries).
  - Still run in-process and remain reasonably fast.
- **Acceptance tests** (few, high value)
  - Run the app in a real browser and test end-to-end flows.
  - This layer often includes **approval-style checks** (accessibility scans, screenshot comparisons).

Think “many small tests, few big tests”.

![Vaadin 8 test pyramid](images/diagrams/svg/test-pyramid-vaadin8.svg)

*Figure: Recommended test-distribution model for Vaadin 8 projects, balancing fast feedback and end-to-end confidence.*

A practical rule for developer happiness: make the default test run fast enough that you’ll actually use it.
In this repository, server-logic unit + integration tests typically run in under a minute, while browser-based end-to-end/approval tests take a couple of minutes more.

---

## 2) Map your Vaadin app into testable layers

A Vaadin 8 app typically has these kinds of code:

- **Backend**: DAOs, services, persistence, event integration.
- **UI**: views, presenters, navigation, validation, access control.
- **Shared components**: reusable UI components and extensions.

The pyramid becomes easier when you decide what you test at each layer:

- Backend rules → unit + integration tests.
- Presenter/UI logic → UI unit tests.
- View flows, security, accessibility, visuals → acceptance tests.

---

## 3) Build the bottom: classic unit tests (JUnit 4 + Mockito)

### What these tests are

**Unit tests** validate behavior in isolation. They should not need Jetty, a browser, or a database.

In this repository, the backend unit tests use:

- **JUnit 4** (`@Test`, `@Before`, `@After`)
- **Mockito** (mocks + verification)

Example (backend unit test with mocked Hibernate):

- `vaadincreate-backend/src/test/java/org/vaadin/tatu/vaadincreate/backend/dao/HibernateUtilTest.java`

### When to write them

Use unit tests when:

- you can express correctness as input/output and invariants
- you want precise regression protection for edge cases
- you want tests that run constantly during development

### Minimal example pattern

```java
@Test
public void commits_transaction_on_success() {
    when(sessionFactory.openSession()).thenReturn(session);
    when(session.beginTransaction()).thenReturn(tx);

    String result = HibernateUtil.inTransaction(s -> "ok");

    assertEquals("ok", result);
    verify(tx).commit();
    verify(session).close();
}
```

Keep Mockito usage focused:

- mock only the boundary you truly need
- verify the observable effects you care about (commit/rollback, close, calls)

---

## 4) Add Vaadin UI unit tests (fast UI logic without a browser)

### What these tests are

Vaadin UI code can be tested without a browser by running the UI in-memory.

This repository uses **TestBench UI Unit Testing** (`UIUnitTest`) to:

- build a UI instance
- navigate
- interact with Vaadin components
- assert focus, enabled states, notifications, and logic

Base class used here:

- `vaadincreate-ui/src/test/java/org/vaadin/tatu/vaadincreate/AbstractUITest.java`

Representative UI unit test:

- `vaadincreate-ui/src/test/java/org/vaadin/tatu/vaadincreate/about/AboutViewTest.java`

### Why this belongs in the unit-test layer

Although it tests UI behavior, it is still **unit-test nature** because:

- no real browser
- no real network
- deterministic and fast

These tests are the workhorse for Vaadin UI logic, including non-happy paths.

### Two modes: unit-test nature vs fast integration-test nature

In Vaadin apps it’s common (and useful) to run UI Unit Tests in two different modes:

- **Unit-test nature**: UI logic tested against mocked or stubbed services.
  - Best when you want isolation and deterministic edge-case coverage.
- **Fast integration-test nature**: UI logic tested against the real service layer backed by an in-memory database.
  - In this repository that typically means the backend services using Hibernate + **H2 in-memory**.
  - This is still “fast” compared to browser tests, but you’re now exercising real persistence boundaries.

Example of a UI Unit Test that calls the real service layer (integration-ish because it uses real backend services):

- `vaadincreate-ui/src/test/java/org/vaadin/tatu/vaadincreate/VaadinCreateUITest.java`

### What to prioritize

Great candidates:

- presenter/view interaction logic
- validation and enable/disable rules
- navigation, shortcuts, focus management
- event-driven UI updates (EventBus usage)
- security behavior that can be validated without a browser

### Minimal example pattern

```java
public class AboutViewTest extends AbstractUITest {

  @Before
  public void setup() throws Exception {
    VaadinCreateUI ui = new VaadinCreateUI();
    mockVaadin(ui);
    login();
    navigate("", AboutView.class);
  }

  @Test
  public void sanitizes_user_input() {
    test($(Button.class).id("admin-edit")).click();
    test($(TextArea.class).id("admins-text-area"))
      .setValue("<img src=1 onerror=alert(1)>");

    // Assert that sanitized content is shown
    assertTrue($(Label.class).id("admins-note").getValue().contains("<img>"));
  }
}
```

Notice what’s missing: no WebDriver, no Jetty, no waiting for network.

---

## 5) Add backend integration tests (real DB, real Hibernate)

### What these tests are

Integration tests validate that multiple real parts work together.

In this repository, backend service tests run against a real Hibernate stack backed by an **in-memory H2 database**.

Example:

- `vaadincreate-backend/src/test/java/org/vaadin/tatu/vaadincreate/backend/service/PurchaseServiceTest.java`

These tests have **integration-test nature** because they cover:

- persistence mappings
- transaction behavior
- service + DAO collaboration
- “works with real DB” correctness

### How to keep them pyramid-friendly

Integration tests should be:

- fewer than unit tests
- still deterministic (use known seed data, avoid relying on clock/timeouts)
- focused on boundary behaviors (persistence, caching, concurrency rules)

A useful pattern is:

- many unit tests for domain rules
- a smaller set of integration tests proving the DB integration

---

## 6) Add architecture tests (guardrails that scale)

### What these tests are

Architecture tests ensure your code stays maintainable as it grows.

This repository uses **ArchUnit** to enforce layering and dependency rules:

- `vaadincreate-ui/src/test/java/org/vaadin/tatu/vaadincreate/ArchitectureTest.java`

These are typically best thought of as **unit-test nature** (fast, in-process), but they test a different “unit”: your architecture.

### Why they complement the pyramid

Architecture tests:

- catch accidental coupling early
- keep the presenter pattern clean
- prevent UI classes from leaking into backend

They reduce the need for expensive acceptance tests just to discover structural regressions.

### Don’t forget conventions: Spotless formatting checks

Architecture rules keep dependencies clean, but day-to-day consistency matters too.
This repository enforces coding conventions with the **Spotless Maven plugin** (configured in the root and inherited by modules).

Treat this as a fast “quality gate” that complements tests:

```bash
mvn spotless:check
```

---

## 7) Put the top layer in a browser: TestBench end-to-end acceptance tests

### What these tests are

Acceptance tests simulate real user behavior through a real browser.

In this repository, that’s done with:

- **Vaadin TestBench** (element APIs, `compareScreen`, screenshot-on-failure)
- **Selenium** (ChromeDriver)
- Note, when using **Vaadin TestBench** version 5.4.0 or newer, Selenium 4 is used and **WebDriverManager** is not required.

Base class:

- `vaadincreate-ui/src/test/java/org/vaadin/tatu/vaadincreate/AbstractViewTest.java`

Example end-to-end acceptance test:

- `vaadincreate-ui/src/test/java/org/vaadin/tatu/vaadincreate/crud/BooksViewIT.java`

These tests have **acceptance test nature** because they validate:

- the app is deployed and usable
- browser-side behavior (DOM, focus, keyboard)
- actual widgetset loading
- real end-to-end flows

They are especially valuable for behaviors that server-side tests can’t fully verify, such as:

- client-side JavaScript patches and extensions
- keyboard/focus behavior implemented in the browser
- rendered DOM attributes and ARIA semantics

This repository also uses **end-to-end tests for custom components** (in the components module). That increases your confidence in component behavior, which in turn makes UI Unit Tests more powerful: if an extension like “HasAttributes” is proven in a real browser, you can trust it when asserting server-side behavior in UI Unit Tests.

### Naming convention

A simple and effective convention used here:

- `*Test.java` → unit tests (run in the normal `test` phase)
- `*IT.java` → integration/acceptance tests (run via Failsafe in `integration-test`/`verify`)

---

## 8) Treat accessibility scans as acceptance/approval tests (tri-state)

### Why “approval” and why tri-state

Automated accessibility scans are incredibly valuable, but in legacy Vaadin 8 they can produce **false positives**.
For example, Vaadin 8’s tooltip implementation can look unusual to axe rules even when it works correctly with screen readers like NVDA.

That’s why it’s practical to treat axe-based checks as **acceptance/approval tests**:

- **Pass**: no violations.
- **Fail (regression)**: a real accessibility issue was introduced.
- **Fail (acceptable)**: the scan flags something that you manually verify is not a real problem (or is a known limitation/exception).

In other words: failures are not always “red means bug”, and may require manual review.

---

## 9) Add accessibility checks where they’re most realistic

### What these tests are

Accessibility checks are most valuable in a real browser because that’s where actual DOM and ARIA attributes exist.

This repository uses **axe-core for Selenium** inside TestBench tests:

- `vaadincreate-ui/src/test/java/org/vaadin/tatu/vaadincreate/about/AboutViewIT.java`
- `vaadincreate-ui/src/test/java/org/vaadin/tatu/vaadincreate/stats/StatsViewIT.java`

Treat these as **acceptance/approval tests**:

- they operate on the rendered DOM
- they validate end-user outcomes

### Minimal example pattern

```java
@Test
public void accessibility() {
  AxeBuilder axe = new AxeBuilder();
  axe.exclude(".v-tooltip");

  Results results = axe.analyze(driver);
  assertTrue(results.violationFree());
}
```

Tip: keep the ruleset stable. If you must disable a rule, document why and keep it local to the view.

---

## 10) Add visual regression tests sparingly (high-value screens only)

### What these tests are

Visual regression tests compare screenshots against baselines.

In this repository, IT tests optionally call `compareScreen("...")`:

- `vaadincreate-ui/src/test/java/org/vaadin/tatu/vaadincreate/stats/StatsViewIT.java`
- `vaadincreate-ui/src/test/java/org/vaadin/tatu/vaadincreate/admin/CategoryManagementViewIT.java`
- `vaadincreate-ui/src/test/java/org/vaadin/tatu/vaadincreate/admin/UserManagementViewIT.java`
- `vaadincreate-ui/src/test/java/org/vaadin/tatu/vaadincreate/crud/BooksViewIT.java`

Baselines are stored in:

- `vaadincreate-ui/reference-screenshots/`

These are best classified as **acceptance/approval tests**.

Like accessibility scans, screenshot comparisons are effectively tri-state:

- **Pass**: UI matches the approved reference.
- **Fail (regression)**: a real UI problem.
- **Fail (needs approval)**: UI changed intentionally; you manually verify the new screenshot and accept it as the new reference.

Also remember that TestBench’s screenshot-on-failure artifacts are primarily for human debugging/approval: a failing test might produce an error screenshot that you still need to inspect to decide whether it’s a real regression.

### How to avoid flakiness

- Keep the set small: pick your “money screens”.
- Stabilize the UI before capture (wait for async loads/animations).
- Allow small tolerance (this repo sets screenshot tolerance and retries in `AbstractViewTest`).
- Run them in a consistent environment (browser version, OS, font rendering).

---

## 11) Wire it into Maven: run the right tests at the right time

### Unit tests (fast) 

Run the default test suite:

```bash
mvn test
```

This runs `*Test.java` tests (backend unit/integration-in-process, UIUnitTest tests, ArchUnit tests).

This is your day-to-day feedback loop: it should stay fast enough that you run it constantly while developing.

### End-to-end acceptance/approval tests (`*IT.java`) 

This repo uses the `it` Maven profile to:

- start Jetty before integration tests
- run Failsafe (`integration-test` + `verify`)
- stop Jetty afterwards

Run:

```bash
mvn clean verify -Pit
```

(Equivalent to the README’s `mvn clean install -Pit` if you want to build artifacts too.)

Remember: this layer includes approval-style checks (axe scans, screenshot comparisons), so a failure may require manual verification before deciding whether it’s a regression.

This is also why these tests are behind the `it` profile: TestBench/Selenium end-to-end tests and axe scans are slower, and separating them keeps the default loop (`mvn test`) fast.

Profile definitions:

- `vaadincreate-ui/pom.xml` (starts/stops Jetty, runs failsafe)
- `vaadincreate-components/pom.xml` (same idea for component ITs)

---

## 12) Keep the pyramid healthy (practical rules)

Use these rules to keep your pyramid effective over time:

1) **Default to unit tests**
   - If you can test it with JUnit/Mockito or UIUnitTest, do that first.

2) **Use integration tests to prove boundaries**
   - Database mappings, transaction behavior, serialization boundaries.

3) **Use acceptance tests for critical user journeys**
   - One test per critical flow is often enough.

4) **Put accessibility and visuals near the top**
   - They are most meaningful against real DOM and rendering.

5) **Avoid duplicating coverage**
   - If a unit test already proves the rule, don’t retest the same rule in the browser unless it’s a truly user-visible risk.

6) **Make flakiness visible and rare**
   - A flaky acceptance test costs more than ten missing unit tests.

---

## 13) A “continuum” checklist you can apply to new features

When you add a feature (a new View/Presenter or a backend capability), walk this continuum:

1. **Unit test the rule** (Mockito/JUnit)
2. **UI unit test the UI logic** (UIUnitTest)
3. **Add 1 integration test if persistence/infra is involved** (H2/Hibernate)
4. **Add 1 acceptance test for the happy path** (TestBench `*IT`)
5. **Add an axe check if the view is user-facing** (treat it as approval)
6. **Add a screenshot baseline only if layout is critical** (treat it as approval)

This keeps your suite fast by default, while still covering what really breaks in production.
