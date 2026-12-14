# React Best Practices

**Version 1.0.0, Vercel Engineering, January 2026.** For agents and LLMs maintaining, generating, or refactoring React and Next.js code.

70 rules in 8 categories, prioritized by impact: one directive plus key caveats per rule here, full incorrect/correct examples in the per-rule `rules/` files listed by number in Detail Files (open only relevant ones with `muse.read`). Waterfalls and bundle first, micro-optimizations last. With React Compiler enabled, manual memoization, dependency tracking, and static JSX hoisting are unnecessary (functional `setState` still recommended).

## 1. Eliminating Waterfalls (CRITICAL)

- **1.1 Check cheap conditions before async flags** (HIGH): evaluate a cheap synchronous guard before `await`ing a flag/remote value it is ANDed with. Keep original order if the guard is expensive, depends on the flag, or side-effect order matters.
- **1.2 Defer await until needed** (HIGH): move `await` into the branch that uses it; check cheap not-found/forbidden exits before fetching more.
- **1.3 Dependency-based parallelization** (CRITICAL, 2-10x): for partial dependencies use `better-all` so each task starts at the earliest moment; without a dependency, create promises first, chain dependents with `.then`, `Promise.all` at the end.
- **1.4 Prevent waterfall chains in API routes** (CRITICAL, 2-10x): in API routes and Server Actions start independent operations immediately, await late.
- **1.5 Promise.all() for independent operations** (CRITICAL, 2-10x): no interdependencies means concurrent, 1 round trip instead of N.
- **1.6 Strategic Suspense boundaries** (HIGH): stream data sections inside `<Suspense>` so layout paints first; share one promise across components with `use()`. Skip for layout-deciding or SEO-critical above-the-fold data, tiny fast queries, or where layout shift is worse than waiting.

## 2. Bundle Size Optimization (CRITICAL)

- **2.1 Avoid barrel file imports** (CRITICAL, 200-800ms import cost): barrels can re-export up to 10,000 modules; tree-shaking does not help for externalized libraries, bundling them slows builds. Next.js 13.5+: keep standard imports, `optimizePackageImports` rewrites them (types/autocomplete preserved); elsewhere import directly (`@mui/material/Button`). Warning: some libraries (notably `lucide-react`) ship no `.d.ts` for deep paths, so direct imports become implicit `any` under `strict`. Affected: `lucide-react`, `@mui/material`, `@mui/icons-material`, `@tabler/icons-react`, `react-icons`, `@headlessui/react`, `@radix-ui/react-*`, `lodash`, `ramda`, `date-fns`, `rxjs`, `react-use`. Cited gains: 15-70% dev boot, 28% builds, 40% cold starts, faster HMR.
- **2.2 Conditional module loading** (HIGH): `import()` large data/modules only when the feature activates; guard with `typeof window !== 'undefined'` to keep it out of the SSR bundle.
- **2.3 Defer non-critical third-party libraries** (MEDIUM): analytics/logging/error tracking load after hydration via `next/dynamic` with `ssr: false`.
- **2.4 Dynamic imports for heavy components** (CRITICAL): `next/dynamic` for large components not needed on initial render (e.g. Monaco, ~300KB).
- **2.5 Prefer statically analyzable paths** (HIGH): literal paths or explicit maps of `() => import(...)` thunks, for both `import()` and server `fs` paths; hidden/composed paths widen bundles and Next.js output file tracing, slowing builds and cold starts.
- **2.6 Preload based on user intent** (MEDIUM): preload heavy bundles on hover/focus or when a feature flag enables them, with the `window` guard above.

## 3. Server-Side Performance (HIGH)

- **3.1 Authenticate Server Actions like API routes** (CRITICAL): `"use server"` functions are public endpoints; verify authentication and authorization inside each action, never rely only on middleware/layout/page guards. Validate input (e.g. zod) too.
- **3.2 Avoid duplicate serialization in RSC props** (LOW, HIGH for primitive arrays): RSC serialization deduplicates by object reference, not value. Send data once and transform (`.toSorted()`, `.filter()`, `.map()`) on the client; new references re-serialize (primitive arrays duplicate fully, object arrays only duplicate structure). Exception: expensive transforms, or client does not need the original.
- **3.3 Avoid shared module state for request data** (HIGH): module scope on the server is process-wide; mutable request/user data there races and leaks across concurrent renders. Keep request data in the render tree. Safe: immutable static config, correctly keyed shared caches, singletons without request data.
- **3.4 Cross-request LRU caching** (HIGH): `React.cache()` is per-request only; use an LRU cache (example: max 1000, 5 min TTL) for data reused across sequential requests. Especially effective on Vercel Fluid Compute (shared instance); in traditional serverless consider Redis.
- **3.5 Hoist static I/O to module level** (HIGH): fonts, logos, config, templates load once at import, not per request (promise or sync `readFileSync`). Not for per-request/user-varying, runtime-changing (use TTL cache), very large, or sensitive assets.
- **3.6 Minimize serialization at RSC boundaries** (HIGH): everything passed to a client component is serialized into the response; pass only fields the client uses.
- **3.7 Parallel data fetching with component composition** (CRITICAL): sibling async components fetch in parallel; a parent awaiting before rendering children serializes them. Use composition/`children` so fetches start together.
- **3.8 Parallel nested data fetching** (CRITICAL): chain each item's dependent fetch inside its own promise (`ids.map(id => getChat(id).then(...))`) so one slow item does not block the rest.
- **3.9 Per-request deduplication with React.cache()** (MEDIUM): dedupe auth, DB queries, heavy computation, and fs work within a request. Cache keys use `Object.is`, so inline object arguments always miss; pass primitives or the same reference. Next.js `fetch` is already request-memoized.
- **3.10 Use after() for non-blocking operations** (MEDIUM): schedule logging/analytics/notifications/cache invalidation with `after()` from `next/server` so they do not block the response. Runs even if the response fails or redirects; works in Server Actions, Route Handlers, and Server Components.

## 4. Client-Side Data Fetching (MEDIUM-HIGH)

- **4.1 Deduplicate global event listeners** (LOW): share one listener across instances via `useSWRSubscription()` plus a module-level callback Map keyed by shortcut.
- **4.2 Passive event listeners for scrolling** (MEDIUM): `{ passive: true }` on touch/wheel listeners that never call `preventDefault()`; not for custom swipe/zoom.
- **4.3 Use SWR for automatic deduplication** (MEDIUM-HIGH): SWR dedupes, caches, and revalidates across instances; immutable variant for static data, `useSWRMutation` for mutations.
- **4.4 Version and minimize localStorage data** (MEDIUM): version-prefixed keys (`userConfig:v2`) with migration, store only needed fields (never tokens/PII/internal flags), always wrap get/set in try-catch (throws in private browsing, quota, disabled storage).

## 5. Re-render Optimization (MEDIUM)

- **5.1 Calculate derived state during rendering** (MEDIUM): if a value derives from props/state, compute it in render; do not store it in state or sync it in an effect. Prefer derived values or keyed resets over effects responding to prop changes.
- **5.2 Defer state reads to usage point** (MEDIUM): do not subscribe to `searchParams`/localStorage if only read inside callbacks; read on demand (e.g. `new URLSearchParams(window.location.search)`).
- **5.3 No useMemo for simple primitive expressions** (LOW-MEDIUM): hook and dependency comparison can cost more than a few operators returning boolean/number/string.
- **5.4 Don't define components inside components** (HIGH): a new component type every render forces full remount, losing state/DOM (inputs lose focus, animations restart, effects re-run). Define outside, pass props.
- **5.5 Hoist default non-primitive props to constants** (MEDIUM): a default `() => {}`/`[]`/`{}` on a memoized component is a new reference per render and breaks `memo()`; extract to a module constant (e.g. `NOOP`).
- **5.6 Extract to memoized components** (MEDIUM): move expensive work into a `memo()` child so the parent can early-return (e.g. loading skeleton) before computing it.
- **5.7 Narrow effect dependencies** (LOW): depend on primitives (`user.id`, not `user`) or a derived boolean (`isMobile`, not raw `width`).
- **5.8 Put interaction logic in event handlers** (MEDIUM): a user action's side effect belongs in its handler, not modeled as state + effect (which re-runs and can duplicate).
- **5.9 Split combined hook computations** (MEDIUM): independent tasks with different dependencies get separate `useMemo`/`useEffect` hooks so one change does not recompute all.
- **5.10 Subscribe to derived state** (MEDIUM): subscribe to a boolean (`useMediaQuery('(max-width: 767px)')`), not a continuous value (window width), to re-render only on transitions.
- **5.11 Use functional setState updates** (MEDIUM): `setItems(curr => ...)` for updates based on current state: stable callbacks, no stale closures, fewer dependencies. Direct updates are fine for static values or values from props/arguments.
- **5.12 Use lazy state initialization** (MEDIUM): `useState(() => expensive())` so index-building, `JSON.parse(localStorage...)`, DOM reads run once, not every render. Unnecessary for cheap primitives/literals.
- **5.13 Use transitions for non-urgent updates** (MEDIUM): `startTransition` around frequent non-urgent updates (e.g. scroll position) to keep the UI responsive.
- **5.14 Use useDeferredValue for expensive derived renders** (MEDIUM): defer the query feeding filtering/charts so input stays snappy; wrap the expensive computation in `useMemo` on the deferred value, and dim results while stale.
- **5.15 Use useRef for transient values** (MEDIUM): frequent values that need no re-render (mouse position, intervals, flags) go in refs; update the DOM node directly via a ref.

## 6. Rendering Performance (MEDIUM)

- **6.1 Animate SVG wrapper, not the SVG element** (LOW): browsers may not GPU-accelerate CSS animation on SVG elements; wrap in a `<div>` and animate that (transform, opacity, translate, scale, rotate).
- **6.2 CSS content-visibility for long lists** (HIGH): `content-visibility: auto` with `contain-intrinsic-size` defers off-screen layout/paint (1000 messages: ~990 skipped, ~10x faster initial render).
- **6.3 Hoist static JSX elements** (LOW): extract static JSX (especially large SVGs) to module scope to avoid re-creation per render.
- **6.4 Optimize SVG precision** (LOW): ~1 decimal place for coordinates, scaled to viewBox; automate with SVGO (`npx svgo --precision=1 --multipass`).
- **6.5 Prevent hydration mismatch without flickering** (MEDIUM): for client-storage-dependent rendering (theme, preferences), inject a synchronous inline script that sets the DOM value before React hydrates; reading localStorage in render breaks SSR, reading it in an effect flashes the default.
- **6.6 Suppress expected hydration mismatches** (LOW-MEDIUM): `suppressHydrationWarning` only for known server/client differences (dates, locale, random IDs); never to hide real bugs, do not overuse.
- **6.7 Use Activity component for show/hide** (MEDIUM): `<Activity mode="visible|hidden">` preserves state/DOM of expensive frequently-toggled components.
- **6.8 Use defer or async on script tags** (HIGH): `defer` for DOM/order-dependent scripts, `async` for independent ones (analytics). In Next.js prefer `next/script` with `strategy`.
- **6.9 Use explicit conditional rendering** (LOW): ternary (`count > 0 ? ... : null`), not `&&`, when the condition can be `0` or `NaN` (which render as text).
- **6.10 Use React DOM resource hints** (HIGH): `prefetchDNS` (later domains), `preconnect` (immediate APIs/CDNs), `preload` (critical resources), `preloadModule` (likely next navigation), `preinit`/`preinitModule` (execute early); especially useful in Server Components.
- **6.11 Use useTransition over manual loading states** (LOW): built-in `isPending` resets correctly on throw, keeps UI responsive, new transitions interrupt pending ones.

## 7. JavaScript Performance (LOW-MEDIUM)

- **7.1 Avoid layout thrashing** (MEDIUM): never interleave style writes with layout reads (`offsetWidth`, `getBoundingClientRect()`, `getComputedStyle()`); batch writes then read once, or batch reads then writes. Prefer CSS classes over inline styles. See csstriggers.com.
- **7.2 Build index maps for repeated lookups** (LOW-MEDIUM): repeated `.find()` by key becomes one Map build plus O(1) gets (1000x1000: 1M ops to 2K).
- **7.3 Cache property access in loops** (LOW-MEDIUM): hoist deep property chains and `arr.length` out of hot loops.
- **7.4 Cache repeated function calls** (MEDIUM): module-level Map cache for pure functions called repeatedly with the same inputs during render (works in utilities/handlers, not just components); single-value cache plus explicit invalidation for cases like login state.
- **7.5 Cache storage API calls** (LOW-MEDIUM): `localStorage`/`sessionStorage`/`document.cookie` reads are synchronous and expensive; cache in a Map, keep writes in sync, invalidate on `storage` events and `visibilitychange` if values can change externally.
- **7.6 Combine multiple array iterations** (LOW-MEDIUM): several `.filter()`/`.map()` passes become one loop.
- **7.7 Defer non-critical work with requestIdleCallback** (MEDIUM): analytics, saving state, prefetching, non-urgent transforms run in idle time; add `{ timeout }` when work must fire, chunk large tasks to idle slices, fall back to `setTimeout(cb, 1)`. Not for feedback the user is waiting on.
- **7.8 Early length check for array comparisons** (MEDIUM-HIGH): differing lengths cannot be equal; check before sorting/deep-comparing/serializing, compare with `toSorted()` and early exit.
- **7.9 Early return from functions** (LOW-MEDIUM): return as soon as the result is determined instead of scanning everything.
- **7.10 Hoist RegExp creation** (LOW-MEDIUM): module-scope constant for fixed patterns, `useMemo` (with escaped query) for dynamic ones. Warning: `/g` regexes carry mutable `lastIndex` state across `test()` calls.
- **7.11 Use flatMap to map and filter in one pass** (LOW-MEDIUM): replaces `.map().filter(Boolean)` and its intermediate array.
- **7.12 Use loop for min/max instead of sort** (LOW): single O(n) pass, empty-array guard. `Math.min(...arr)` only for small arrays; spread throws on very large ones (about 124k in Chrome 143, 638k in Safari 18).
- **7.13 Use Set/Map for O(1) lookups** (LOW-MEDIUM): repeated `includes()` membership checks become `Set.has()`.
- **7.14 Use toSorted() instead of sort() for immutability** (MEDIUM-HIGH): `.sort()` mutates props/state in place and breaks React's immutability model; `.toSorted()` copies (Chrome 110+, Safari 16+, Firefox 115+, Node 20+; fallback `[...items].sort(...)`). Siblings: `.toReversed()`, `.toSpliced()`, `.with()`.

## 8. Advanced Patterns (LOW)

- **8.1 Do not put Effect Events in dependency arrays** (LOW): `useEffectEvent` identity changes every render by design; depend on the reactive values and call the Effect Event inside the effect. Including it re-runs the effect every render and trips the hooks lint rule.
- **8.2 Initialize app once, not per mount** (LOW-MEDIUM): app-wide init in `useEffect([])` re-runs on remount (twice in dev); use a module-level `didInit` guard or top-level init in the entry module.
- **8.3 Store event handlers in refs** (LOW): keep subscriptions stable when callbacks change; the rule file's recommended implementation is `useEffectEvent` rather than a manual ref.
- **8.4 useEffectEvent for stable callback refs** (LOW): access latest values in callbacks without adding them to dependency arrays, avoiding effect re-runs and stale closures.

## References

https://react.dev, https://nextjs.org, https://swr.vercel.app, https://github.com/shuding/better-all, https://github.com/isaacs/node-lru-cache, https://vercel.com/blog/how-we-optimized-package-imports-in-next-js, https://vercel.com/blog/how-we-made-the-vercel-dashboard-twice-as-fast

## Detail Files

The 70 per-rule files below hold full explanations and incorrect/correct examples for the same-numbered rule. Open the one you are applying with `muse.read`; do not load them all.

- Rules 1: 1.1 `rules/async-cheap-condition-before-await.md`; 1.2 `rules/async-defer-await.md`; 1.3 `rules/async-dependencies.md`; 1.4 `rules/async-api-routes.md`; 1.5 `rules/async-parallel.md`; 1.6 `rules/async-suspense-boundaries.md`
- Rules 2: 2.1 `rules/bundle-barrel-imports.md`; 2.2 `rules/bundle-conditional.md`; 2.3 `rules/bundle-defer-third-party.md`; 2.4 `rules/bundle-dynamic-imports.md`; 2.5 `rules/bundle-analyzable-paths.md`; 2.6 `rules/bundle-preload.md`
- Rules 3: 3.1 `rules/server-auth-actions.md`; 3.2 `rules/server-dedup-props.md`; 3.3 `rules/server-no-shared-module-state.md`; 3.4 `rules/server-cache-lru.md`; 3.5 `rules/server-hoist-static-io.md`; 3.6 `rules/server-serialization.md`; 3.7 `rules/server-parallel-fetching.md`; 3.8 `rules/server-parallel-nested-fetching.md`; 3.9 `rules/server-cache-react.md`; 3.10 `rules/server-after-nonblocking.md`
- Rules 4: 4.1 `rules/client-event-listeners.md`; 4.2 `rules/client-passive-event-listeners.md`; 4.3 `rules/client-swr-dedup.md`; 4.4 `rules/client-localstorage-schema.md`
- Rules 5: 5.1 `rules/rerender-derived-state-no-effect.md`; 5.2 `rules/rerender-defer-reads.md`; 5.3 `rules/rerender-simple-expression-in-memo.md`; 5.4 `rules/rerender-no-inline-components.md`; 5.5 `rules/rerender-memo-with-default-value.md`; 5.6 `rules/rerender-memo.md`; 5.7 `rules/rerender-dependencies.md`; 5.8 `rules/rerender-move-effect-to-event.md`; 5.9 `rules/rerender-split-combined-hooks.md`; 5.10 `rules/rerender-derived-state.md`; 5.11 `rules/rerender-functional-setstate.md`; 5.12 `rules/rerender-lazy-state-init.md`; 5.13 `rules/rerender-transitions.md`; 5.14 `rules/rerender-use-deferred-value.md`; 5.15 `rules/rerender-use-ref-transient-values.md`
- Rules 6: 6.1 `rules/rendering-animate-svg-wrapper.md`; 6.2 `rules/rendering-content-visibility.md`; 6.3 `rules/rendering-hoist-jsx.md`; 6.4 `rules/rendering-svg-precision.md`; 6.5 `rules/rendering-hydration-no-flicker.md`; 6.6 `rules/rendering-hydration-suppress-warning.md`; 6.7 `rules/rendering-activity.md`; 6.8 `rules/rendering-script-defer-async.md`; 6.9 `rules/rendering-conditional-render.md`; 6.10 `rules/rendering-resource-hints.md`; 6.11 `rules/rendering-usetransition-loading.md`
- Rules 7: 7.1 `rules/js-batch-dom-css.md`; 7.2 `rules/js-index-maps.md`; 7.3 `rules/js-cache-property-access.md`; 7.4 `rules/js-cache-function-results.md`; 7.5 `rules/js-cache-storage.md`; 7.6 `rules/js-combine-iterations.md`; 7.7 `rules/js-request-idle-callback.md`; 7.8 `rules/js-length-check-first.md`; 7.9 `rules/js-early-exit.md`; 7.10 `rules/js-hoist-regexp.md`; 7.11 `rules/js-flatmap-filter.md`; 7.12 `rules/js-min-max-loop.md`; 7.13 `rules/js-set-map-lookups.md`; 7.14 `rules/js-tosorted-immutable.md`
- Rules 8: 8.1 `rules/advanced-effect-event-deps.md`; 8.2 `rules/advanced-init-once.md`; 8.3 `rules/advanced-event-handler-refs.md`; 8.4 `rules/advanced-use-latest.md`

- `rules/_sections.md`: section metadata (titles, impacts, descriptions); open when checking category definitions.
- `rules/_template.md`: template for authoring a new rule; open only when adding a rule.
- `SKILL.md`: skill entry point and Muse adaptation notes; open first when this skill triggers.
- `skill.yaml`: skill name, trigger description, and category; open when checking how the skill is selected.
- `README.md`: upstream structure and build/validate commands; open for provenance or regenerating upstream outputs.
- `SOURCES.md`: where this skill was taken from, license, and what was discarded; open for provenance questions.
