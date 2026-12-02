# Reading Notes — Lab 16.2

## Article 1: GraphQL vs REST: A Comprehensive Comparison (Hygraph)

- What REST is: (Representational State Transfer) is an architectural style where each resource has its own URL (endpoint), used with HTTP methods like GET, POST, PUT and DELETE.
- What GraphQL is: a query language for APIs, first made at Facebook. The client asks for exactly the data it wants through one endpoint, and the answer is always JSON.
- Over-fetching example: `/burgers` sends price, ingredients and calories even when I only need names. `burgers { name }` in GraphQL sends just the names.
- Schema: GraphQL is strongly typed. The schema gives auto-generated docs and tools like GraphQL Code Generator. REST has no built-in type safety.
- Versioning: REST often needs v1/v2 versions. GraphQL usually doesn't, because clients only ask for the fields they use, but schema changes still need planning.
- When to use each: REST for one data source and simple, stable needs. GraphQL for complex or changing data and many data sources. You can also use both.
- One thing that surprised me: GraphQL has subscriptions for real-time updates built in. REST needs extra setup for that.

