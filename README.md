# Lab 16.2 — API Flexibility Analysis (REST vs GraphQL)

## What this is
A reading and reflection lab comparing **REST** and **GraphQL** APIs: over-fetching and under-fetching, endpoints and schemas, caching, and when each one makes sense.

## Files
- [reflection.md](reflection.md) — my graded reflection answering the 3 questions (441 words)
- [reading-notes.md](reading-notes.md) — my notes from the three articles

## Resources
- [GraphQL vs REST: A Comprehensive Comparison](https://hygraph.com/blog/graphql-vs-rest-apis) (Hygraph)
- [Is GraphQL Better Than REST? A Comparison](https://tailcall.run/graphql/graphql-vs-rest-api-comparison/) (Tailcall)
- [GraphQL vs REST: API Showdown](https://medium.com/@programordie/graphql-vs-rest-api-showdown-fcf11d9c4fe6) (Medium)

## What I learned / trip-ups
- **Over-fetching** means getting more data than I need. **Under-fetching** means not getting enough, so I have to make more requests.
- REST has **many endpoints**, one per resource. GraphQL has **one endpoint**, and the query decides what comes back.
- A GraphQL **schema** is like a contract: the frontend can see every field and its type before writing any code.
- REST is easier to **cache**, because each URL can be cached with normal HTTP headers. GraphQL queries are all different, so caching takes extra work 😅
- Neither one "wins." REST fits simple, stable APIs, and GraphQL fits apps with lots of connected data and many different clients.