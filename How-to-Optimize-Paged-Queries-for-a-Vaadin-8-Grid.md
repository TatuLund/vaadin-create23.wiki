# How to Optimize Paged Queries for a Vaadin 8 Grid (and avoid N+1)

This project already contains a good, production-grade pattern for **fast Vaadin 8 Grid pagination** backed by Hibernate/JPA *without* triggering the classic **N+1 select** problem.

The concrete example is the Purchase history view:

- UI Grid: `vaadincreate-ui/src/main/java/org/vaadin/tatu/vaadincreate/purchases/PurchaseHistoryGrid.java`
- Presenter: `vaadincreate-ui/src/main/java/org/vaadin/tatu/vaadincreate/purchases/PurchaseHistoryPresenter.java`
- Service: `vaadincreate-backend/src/main/java/org/vaadin/tatu/vaadincreate/backend/service/PurchaseServiceImpl.java`
- DAO: `vaadincreate-backend/src/main/java/org/vaadin/tatu/vaadincreate/backend/dao/PurchaseDao.java`

This tutorial walks through the *why* and the *how* of that implementation so you can replicate it for other large, relational datasets.

---

## The problem: paging + lazy relationships + Grid details = N+1

A Vaadin 8 `Grid` renders visible rows and will repeatedly call your data provider as the user scrolls.

In `PurchaseHistoryGrid`, each row displays fields from multiple associations:

- `p.getRequester().getName()`
- `p.getApprover().getName()`
- `p.getLines()` (and inside details: `line.getProduct().getProductName()`)

If those are mapped as lazy in Hibernate (typical), a “simple paged query” like:

```java
// Don't copy-paste: this is the problematic shape
List<Purchase> page = session.createQuery(
    "from Purchase p where p.requester = :requester order by p.createdAt desc",
    Purchase.class)
  .setFirstResult(offset)
  .setMaxResults(limit)
  .list();

// Later, while rendering rows:
page.forEach(p -> p.getLines().size()); // triggers extra SQL per row
```

…will often produce **1 query for the page + N queries for lines + N queries for products**, etc.

That’s the N+1 problem.

Tip: The fastest way to confirm you have an N+1 (and to prove you fixed it) is to trace database calls while scrolling the Grid. If you have OpenTelemetry enabled, you can see the query count explode with the naive approach and collapse back to a small, stable number with the optimized approach.

See: [How to Use OpenTelemetry in a Vaadin 8 Application](https://github.com/TatuLund/vaadin-create23/wiki/How-to-Use-OpenTelemetry-in-a-Vaadin-8-Application) 

---

## Why “just join fetch everything” is not enough (with pagination)

A tempting fix is:

```java
select distinct p
from Purchase p
left join fetch p.lines l
left join fetch l.product
order by p.createdAt desc
```

But **join-fetching a collection** (`p.lines`) multiplies rows in the SQL result set.

When you then apply pagination (`setFirstResult`/`setMaxResults`) *on that query*, you are paginating the multiplied rows, not the root entities. In practice this leads to:

- Missing or duplicated `Purchase` rows on pages
- Unstable page sizes
- Performance surprises

So you need a pattern that:

1. Paginates *root entities* correctly.
2. Still fetches all the needed associations efficiently.

---

## The solution used here: two-step paging (IDs first, then fetch graph)

![Two-step paged query strategy](images/diagrams/svg/grid-paged-queries-two-step.svg)

*Figure: N+1-prone query shape versus ID-first two-step fetching that keeps pagination stable and query counts bounded.*

In `PurchaseDao`, the paging methods (`findByRequester`, `findAll`, `findByApproverAndStatus`) all share the same approach:

### Step 1: Query only the page of IDs

Example from `findByRequester`:

```java
var purchaseIds = session.createQuery(
    "select p.id from Purchase p " +
    "where p.requester = :requester " +
    "order by p.createdAt desc",
    Integer.class)
  .setParameter("requester", requester)
  .setFirstResult(offset)
  .setMaxResults(limit)
  .list();
```

Why it’s fast and correct:

- IDs are small and cheap to page.
- Paging happens on *one row per purchase*.
- Sorting is stable and deterministic.

### Step 2: Fetch the full object graph for those IDs (one query)

This is centralized in `fetchPurchasesWithLinesByIds(...)`:

```java
select distinct p
from Purchase p
left join fetch p.requester
left join fetch p.approver
left join fetch p.lines l
left join fetch l.product
where p.id in (:ids)
```

Key points:

- This eliminates the N+1 problem by fetching everything the Grid needs in one go.
- `distinct` removes duplicate root entities created by the join to `p.lines`.

### Step 3: Restore the original order

A subtle but important detail: `where p.id in (:ids)` does **not** guarantee result order.

So the DAO reorders the fetched purchases to match the ID page order:

```java
var purchasesById = new HashMap<Integer, Purchase>();
// ... populate map

var ordered = new ArrayList<Purchase>(purchaseIds.size());
for (var id : purchaseIds) {
  var purchase = purchasesById.get(id);
  if (purchase != null) {
    ordered.add(purchase);
  }
}
return ordered;
```

This makes pagination deterministic for the Grid.

---

## Don’t forget the count query (Grid needs it)

A Vaadin Grid with a callback data provider needs both:

- `fetch(offset, limit)`
- `count()`

In this project the DAO/service provide dedicated count queries, e.g.:

```java
select count(p)
from Purchase p
where p.requester = :requester
```

Notice what’s *not* in the count query:

- No `join fetch`
- No collection joins

Counts should be minimal and index-friendly.

---

## Wiring it to Vaadin 8 Grid: `CallbackDataProvider`

`PurchaseHistoryGrid` connects paging to the backend like this:

```java
DataProvider<Purchase, Void> dataProvider = new CallbackDataProvider<>(
  query -> {
    int offset = query.getOffset();
    int limit = query.getLimit();
    return presenter.fetchPurchases(mode, offset, limit, currentUser).stream();
  },
  query -> (int) presenter.countPurchases(mode, currentUser)
);

grid.setDataProvider(dataProvider);
```

Notes:

- Vaadin drives paging by calling `query.getOffset()` and `query.getLimit()`.
- This implementation ignores Grid sorting/filtering and uses a fixed backend order (`createdAt desc`). That’s totally valid when your UX doesn’t allow sorting.

---

## Separation of concerns: who owns what?

This stack is intentionally layered:

### Grid / View layer (`PurchaseHistoryGrid`)

Responsibilities:

- Configure columns and details rendering.
- Connect `CallbackDataProvider` to the presenter.
- Render data; *no Hibernate and no transactions*.

### Presenter (`PurchaseHistoryPresenter`)

Responsibilities:

- Provide a UI-friendly API: `fetchPurchases(...)` and `countPurchases(...)`.
- Own “live update” behavior via `EventBus` (refreshing the grid on events).
- Keep the view ignorant of service lookup (`PurchaseService.get()`).

### Service layer (`PurchaseServiceImpl`)

Responsibilities:

- Select which DAO query to run based on `PurchaseHistoryMode`.
- Validate inputs (mode/user not null).
- Act as the natural seam for future caching, security checks, or multi-DAO orchestration.

### DAO layer (`PurchaseDao`)

Responsibilities:

- Perform **the optimized Hibernate queries**.
- Encapsulate the “IDs first, then fetch graph” pattern.
- Hide session/transaction handling behind `HibernateUtil.inSession(...)`.

This is why the UI code stays clean while the DB access stays efficient.

---

## When to use this pattern (rule of thumb)

Use “IDs first → fetch graph” when:

- You need pagination (`offset/limit`) on an entity that has
  - one-to-many / many-to-many collections you must render, and
  - lazy associations you don’t want to load per-row.
- The Grid renders nested data (details rows, component columns, derived fields).

Avoid it (or reconsider) when:

- The page size is huge (because `IN (:ids)` grows).
- The object graph is very large per row and you don’t actually need it.

In those cases, alternatives include:

- DTO/projection queries that return exactly what the Grid needs
- “Fetch on demand” details (load lines when details row opens)
- Hibernate batch fetching (`@BatchSize`) for some associations

---

## Quick checklist for your next optimized Grid query

1. **Decide your root order** (e.g. `createdAt desc`).
2. **ID query**: `select p.id ... order by ...` + `setFirstResult` + `setMaxResults`.
3. **Fetch query**: `select distinct p ... left join fetch ... where p.id in (:ids)`.
4. **Reorder results** to match the ID list.
5. **Count query**: minimal `select count(p) ...` without joins.
6. **CallbackDataProvider**: call service/presenter with `offset` and `limit`.
7. **Verify with telemetry**: scroll the Grid and confirm the number of DB queries per page is stable (OpenTelemetry makes this obvious).

If you follow those steps, you’ll typically get:

- Stable paging behavior
- No N+1 queries during Grid rendering
- Clean UI code with clear boundaries
