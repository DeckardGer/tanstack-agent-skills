# load-ensure-query-data: Await `queryClient.query` in Loaders

## Priority: HIGH

## Explanation

When integrating TanStack Router with TanStack Query, await `queryClient.query(options)` in loaders. It respects the query's `staleTime` (reuses fresh cached data, refetches stale data), awaits the data if it is missing, throws so the route's error boundary can show the failure, and returns the data for potential use. It replaces `ensureQueryData`, `fetchQuery` and `prefetchQuery`, which are deprecated in TanStack Query v5.107+.

## Bad Example

```tsx
// Fire-and-forget (the old prefetchQuery) - doesn't wait, hides errors
export const Route = createFileRoute('/posts/$postId')({
  loader: async ({ params, context: { queryClient } }) => {
    // .catch swallows errors, and nothing awaits the fetch
    queryClient.query({
      queryKey: ['posts', params.postId],
      queryFn: () => fetchPost(params.postId),
    }).catch(() => {})
    // No await - might not complete before render
    // No return value to use
  },
})

// Fetching directly - bypasses TanStack Query cache
export const Route = createFileRoute('/posts')({
  loader: async () => {
    const posts = await fetchPosts()  // Not cached
    return { posts }
  },
})
```

## Good Example

```tsx
// Define queryOptions for reuse
const postQueryOptions = (postId: string) =>
  queryOptions({
    queryKey: ['posts', postId],
    queryFn: () => fetchPost(postId),
    staleTime: 5 * 60 * 1000,  // 5 minutes
  })

export const Route = createFileRoute('/posts/$postId')({
  loader: async ({ params, context: { queryClient } }) => {
    // queryClient.query:
    // - Returns cached data if fresh
    // - Fetches and caches if missing or stale
    // - Awaits completion
    // - Throws on error (caught by error boundary)
    await queryClient.query(postQueryOptions(params.postId))
  },
  component: PostPage,
})

function PostPage() {
  const { postId } = Route.useParams()

  // Data guaranteed to exist from loader
  const { data: post } = useSuspenseQuery(postQueryOptions(postId))

  return <PostContent post={post} />
}
```

## Good Example: Multiple Parallel Queries

```tsx
export const Route = createFileRoute('/dashboard')({
  loader: async ({ context: { queryClient } }) => {
    // Parallel data fetching
    await Promise.all([
      queryClient.query(statsQueries.overview()),
      queryClient.query(activityQueries.recent()),
      queryClient.query(notificationQueries.unread()),
    ])
  },
})
```

## Good Example: Dependent Queries

```tsx
export const Route = createFileRoute('/users/$userId/posts')({
  loader: async ({ params, context: { queryClient } }) => {
    // First query needed for second
    const user = await queryClient.query(userQueries.detail(params.userId))

    // Dependent query uses result
    await queryClient.query(postQueries.byAuthor(user.id))
  },
})
```

## Router Configuration for TanStack Query

```tsx
// router.tsx
const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      staleTime: 60 * 1000,  // 1 minute default
    },
  },
})

export const router = createRouter({
  routeTree,
  context: { queryClient },

  // Let TanStack Query manage caching
  defaultPreloadStaleTime: 0,

  // SSR: Dehydrate query cache
  dehydrate: () => ({
    queryClientState: dehydrate(queryClient),
  }),

  // SSR: Hydrate on client
  hydrate: (dehydrated) => {
    hydrate(queryClient, dehydrated.queryClientState)
  },

  // Wrap with QueryClientProvider
  Wrap: ({ children }) => (
    <QueryClientProvider client={queryClient}>
      {children}
    </QueryClientProvider>
  ),
})
```

## Which Call

| Call | Returns | Throws | Stale cache | Use Case |
|------|---------|--------|-------------|----------|
| `await query(options)` | Data | Yes | Refetches | Route loaders (recommended) |
| `await query({ ...options, staleTime: 'static' })` | Data | Yes | Returns cached | Data that should never refetch on navigation (was `ensureQueryData`) |
| `void query(options).catch(noop)` | Nothing awaited | No | Refetches | Background prefetching (was `prefetchQuery`) |

## Context

- `await queryClient.query(options)` is the recommended call for route loaders
- Respects `staleTime` - won't refetch fresh cached data
- Errors propagate to route error boundaries
- Use `queryOptions()` factory for type-safe, reusable query definitions
- Set `defaultPreloadStaleTime: 0` to let TanStack Query manage cache
- Pair with `useSuspenseQuery` in components for guaranteed data
