# pf-ensure-query-data: Read the Cache First with `staleTime: 'static'`

## Priority: MEDIUM

## Explanation

`queryClient.query(options)` is the one imperative read in TanStack Query v5.107+. It returns the data, throws on error, and respects the query's `staleTime`: it fetches when the cache is empty or stale, and returns cached data when it is fresh.

When you want cached data whenever there is any, and a fetch only on a cache miss, pass `staleTime: 'static'`. That is exactly what the deprecated `ensureQueryData` did. Use it for data that does not change while the app is open, or where a stale value is fine until the next explicit refetch.

`ensureQueryData`, `fetchQuery` and `prefetchQuery` are deprecated and will be removed in the next major version.

## Bad Example

```tsx
// Deprecated: will be removed in the next major version
loader: async ({ params, context: { queryClient } }) => {
  await queryClient.ensureQueryData({
    queryKey: ['post', params.postId],
    queryFn: () => fetchPost(params.postId),
  })
}

// Refetches every time the loader runs when staleTime is 0 (the default),
// even though the page would be fine with what is cached
loader: async ({ params, context: { queryClient } }) => {
  await queryClient.query({
    queryKey: ['post', params.postId],
    queryFn: () => fetchPost(params.postId),
  })
}
```

## Good Example

```tsx
loader: async ({ params, context: { queryClient } }) => {
  // Returns cached data if there is any; fetches only on a cache miss
  await queryClient.query({
    queryKey: ['post', params.postId],
    queryFn: () => fetchPost(params.postId),
    staleTime: 'static',
  })
}
```

## Good Example: Cached Now, Refreshed in the Background

```tsx
import { noop } from '@tanstack/react-query'

loader: async ({ params, context: { queryClient } }) => {
  const options = postQueryOptions(params.postId)
  // Render with whatever is cached (or wait for the first fetch)...
  const post = await queryClient.query({ ...options, staleTime: 'static' })
  // ...and refetch in the background if it is stale, without blocking or throwing
  void queryClient.query(options).catch(noop)
  return post
}
```

## API Comparison

| Call | Returns | On error | Cache hit (fresh) | Cache hit (stale) | Cache miss |
|------|---------|----------|-------------------|-------------------|------------|
| `query(options)` | `TData` | Throws | Returns cached | Refetches | Fetches |
| `query({ ...options, staleTime: 'static' })` | `TData` | Throws | Returns cached | Returns cached | Fetches |
| `query(options).catch(noop)` | `TData \| undefined` | Swallows | Returns cached | Refetches | Fetches |

| Deprecated | Replace with |
|------------|--------------|
| `ensureQueryData(options)` | `query({ ...options, staleTime: 'static' })` |
| `fetchQuery(options)` | `query(options)` |
| `prefetchQuery(options)` | `query(options).catch(noop)` |
| `ensureInfiniteQueryData` / `fetchInfiniteQuery` / `prefetchInfiniteQuery` | `infiniteQuery(...)`, the same way |

## Context

- In route loaders, `query(options)` is usually what you want: it respects the `staleTime` set in your `queryOptions`, so fresh data is reused and stale data is refreshed
- Add `staleTime: 'static'` only where cached data should always win
- `query()` does not retry unless `retry` is set (observers do), so a loader fails fast
- Pair with a `queryOptions` factory to share the key and function between loader and component
