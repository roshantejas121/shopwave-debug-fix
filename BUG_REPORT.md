# ShopWave React State Management Bug Report

## Bug #1 — Effect dependency feedback loop

**File:** `src/pages/ProductSearch.jsx`
**Line(s):** 34–51 in the starter file

### Expected Behaviour

The product-search effect should run when the user changes the search query, fetch the matching products once, and update the results without triggering another search for the same query.

### Actual Behaviour

Opening `/products` and entering a query causes repeated identical requests in the Network tab. Each response updates the `results` state, and the page can become unresponsive because the effect keeps running.

### Root Cause

The effect reads `query` but also lists `results` as a dependency even though the effect itself calls `setResults`. Updating `results` changes a dependency, which re-runs the effect; the effect then updates `results` again, creating a state–effect feedback loop. Values written by the effect do not belong in its dependency array when they are not external inputs to the effect.

### Fix Applied

Removed `results` from the dependency array, leaving only `query`, the value that controls which products must be fetched.

**Before:**

```jsx
}, [query, results]);
```

**After:**

```jsx
}, [query]);
```

The effect now runs only when the query changes and no longer re-triggers itself when results arrive.

## Bug #2 — Uncontrolled requests and stale asynchronous results

**File:** `src/pages/ProductSearch.jsx`
**Line(s):** 34–57 in the starter file

### Expected Behaviour

Typing should produce a controlled search experience. The application should wait briefly for typing to settle, avoid unnecessary requests for intermediate keystrokes, and display results for the latest query even when responses complete in an unexpected order.

### Actual Behaviour

Every keystroke immediately starts a request. Multiple requests remain in flight at once, and because the mock API has variable latency, an older request can resolve after a newer request and overwrite the screen with stale results.

### Root Cause

The asynchronous effect has neither a debounce nor a cleanup function. Consequently, every query change starts another request, and there is no mechanism to discard a response belonging to an obsolete query. The last response to resolve, rather than the latest query, determines the displayed results.

### Fix Applied

Added a short debounce timer and an effect cleanup function. Cleanup clears a pending timer, marks the current request as stale, and prevents that request's response from updating state. This keeps the request count controlled and ensures only the latest query can update the UI.

**Before:**

```jsx
searchProducts(query).then((data) => {
  setResults(data);
  setLoading(false);
});
```

**After:**

```jsx
let ignore = false;
const debounceTimer = setTimeout(() => {
  searchProducts(query).then((data) => {
    if (!ignore) {
      setResults(data);
      setLoading(false);
    }
  });
}, 300);

return () => {
  clearTimeout(debounceTimer);
  ignore = true;
};
```

## Bug #3 — Direct mutation with the same state reference

**File:** `src/pages/OrderManager.jsx`
**Line(s):** 52–59 in the starter file

### Expected Behaviour

After the status update succeeds, the selected order's status badge and dropdown should immediately show the new status without a page reload.

### Actual Behaviour

The update API returns success, but the coloured badge remains unchanged on screen. The status object is changed in memory, yet React does not reliably render the new value.

### Root Cause

The handler mutates an order object inside the existing `orders` array and passes that same array reference to `setOrders`. React uses reference equality for state updates; because the array reference is unchanged, React can treat the update as unchanged and skip the required re-render.

### Fix Applied

Replaced the in-place mutation with an immutable `map` update that creates a new array and a new object only for the changed order.

**Before:**

```jsx
const updatedOrders = orders;
const order = updatedOrders.find((o) => o.id === orderId);
if (order) {
  order.status = newStatus;
}
setOrders(updatedOrders);
```

**After:**

```jsx
setOrders((currentOrders) =>
  currentOrders.map((order) =>
    order.id === orderId ? { ...order, status: newStatus } : order
  )
);
```

This gives React new references to compare and makes the badge update immediately.

## Verification Plan

The completed app will be verified with a production build and by exercising the `/products` and `/orders` scenarios. The final pull request description will include the live deployment URL once deployment access is available.
