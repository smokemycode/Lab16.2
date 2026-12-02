# Reading Notes — Lab 16.2

## Article 1: GraphQL vs REST: A Comprehensive Comparison (Hygraph)

- What REST is: (Representational State Transfer) is an architectural style where each resource has its own URL (endpoint), used with HTTP methods like GET, POST, PUT and DELETE.
- What GraphQL is: a query language for APIs, first made at Facebook. The client asks for exactly the data it wants through one endpoint, and the answer is always JSON.
- Over-fetching example: `/burgers` sends price, ingredients and calories even when I only need names. `burgers { name }` in GraphQL sends just the names.
- Schema: GraphQL is strongly typed. The schema gives auto-generated docs and tools like GraphQL Code Generator. REST has no built-in type safety.
- Versioning: REST often needs v1/v2 versions. GraphQL usually doesn't, because clients only ask for the fields they use, but schema changes still need planning.
- When to use each: REST for one data source and simple, stable needs. GraphQL for complex or changing data and many data sources. You can also use both.
- One thing that surprised me: GraphQL has subscriptions for real-time updates built in. REST needs extra setup for that.

## Article 2: Is GraphQL Better Than REST? A Comparison (Tailcall)

- Endpoints: REST uses many URLs, like `GET /users/123`, `GET /users/123/posts` and `GET /posts/123/comments`. GraphQL uses one endpoint for queries and mutations.
- Under-fetching example: getting a user and their posts takes 2 REST requests. GraphQL gets both in 1 query.
- Caching: REST uses normal HTTP caching (ETags, cache-control headers). GraphQL caching is harder because every query can be different, so it needs field-level or custom caching.
- Trade-off: GraphQL moves complexity to the client, which has to write the queries and handle the data shape that comes back.
- When to use each: REST for simple or public APIs. GraphQL for many frontend clients with different needs, UIs that change often, or complex connected data.
- One thing that surprised me: the article suggests a hybrid, where GraphQL combines data from several sources and REST still handles the business logic.

## Article 3: GraphQL vs REST: API Showdown (Medium, programordie)

- Endpoints: REST has one endpoint per resource. GraphQL usually has just `/graphql`.
- Flexibility: with REST, a new data need often means a new endpoint. With GraphQL, you change the query instead.
- Caching: REST gets HTTP caching for free. GraphQL needs a custom caching setup.
- Complexity: REST is easier to learn and build. GraphQL needs more setup (a schema and resolvers) but scales better for complex data.
- Verdict: REST for simple APIs, quick MVPs and apps that benefit from caching. GraphQL for data-heavy apps with lots of relationships.
- One thing that surprised me: GitHub moved to GraphQL for more flexible queries, but Twitter kept REST because it's simpler and works for their developers.