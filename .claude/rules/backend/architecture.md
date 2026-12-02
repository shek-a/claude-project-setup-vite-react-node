---
paths:
  - "apps/backend/**/*.ts"
---

# Backend architecture (DDD, hexagonal)

Each bounded context lives in `apps/backend/src/<context>/`:
- `domain/`: aggregates, entities, value objects, domain services, domain events, repository interfaces. Pure TypeScript; no framework, database, or HTTP imports (ESLint enforces this).
- `application/`: one use case per class or function. Loads aggregates through repository interfaces, calls domain methods, saves, publishes events.
- `infrastructure/`: repository implementations, external service adapters.
- `http/`: route handlers only: parse input with the shared Zod schema, call one use case, map the result to an HTTP response.

Rules:
- Dependencies point inward: http → application → domain. Infrastructure implements interfaces defined in domain/application.
- Inside `domain/`, keep one flat folder only while it reads at a glance (about ten files). Past that, group by concept, named in the ubiquitous language, never by technical pattern alone: one folder per aggregate (`car/`: the root, its serialisable state and read view, its lifecycle operations, its events, and the tests of the capabilities it owns); a folder for the entities it owns when they are many (`bookings/`); `value-objects/`; a folder for the policies a change is most likely to replace, named as the domain names them (`pricing/`, `eligibility/`), each policy its own file in an ordered list or keyed map rather than a branch in a code path; and `testing/` for hand-placement builders used only by tests. Tests sit beside the code they cover inside those folders; the `@/` alias makes a later move cheap, so regroup the moment the flat folder stops reading.
- Invariants are enforced inside the aggregate. State changes only through aggregate methods named after domain operations; no public setters. Code outside the aggregate never holds references to objects inside it.
- One aggregate per transaction. When an operation must also change a second aggregate, that change reacts to a domain event; eventual consistency between aggregates is intended.
- Domain events are named in the past tense (`CarReturnedLate`) and raised by the aggregate root.
- Names the outside world depends on (event names, queue and topic names, header names, cache-key prefixes, job names) are defined once in the context that owns them; publishers and subscribers import the same constant instead of retyping the string.
- Entities are equal when their IDs are equal. Value objects have no ID, are equal when all their attributes are equal, are immutable, and validate themselves on creation.
- The domain never reads the clock or generates randomness itself: no `new Date()`, `Date.now()`, `Math.random()`, or `crypto.randomUUID()` in `domain/`. The use case gets the current time and new IDs from `Clock` and `IdGenerator` ports and passes them in as arguments (`rental.extend(period, now)`); infrastructure implements the ports, and tests pass fixed values.
- A rule that spans several aggregates, or belongs to none of them, goes in a stateless domain service in `domain/` (e.g. `RentalEligibility`). It takes aggregates as arguments and does no I/O; the use case loads them and passes them in. Never put such rules in a use case or handler. A domain service is a last resort: behavior that fits on an entity belongs there, or the model turns anemic.
- One repository per aggregate root, returning fully constructed aggregates, never ORM models or raw rows. Other contexts reference an aggregate by ID, never by object.
- A context's public interface is its `index.ts`: the use cases and queries other contexts may call, the DTOs they take and return, and the domain events it publishes. It never exports aggregates or entities. Other contexts import only that file, never its `domain/`, `application/`, `infrastructure/`, or `http/` (ESLint enforces this). Only the composition root that wires the app together may import internals.
- Each context owns its data. Never read or write another context's tables; call its interface or react to its events.
- Secrets (database URLs, API keys, signing keys) come from the platform's environment, never from a committed file. Never log the parsed config or return it in an error response.
- Call another context's interface for a command (the caller needs the result now and owns the decision); publish an event for a reaction. Two contexts never depend on each other in both directions. Translate another context's DTOs into your own terms at the boundary.
- A context calls another only through a port it defines in its own `application/`, in its own terms (`CarAvailability`), implemented by an adapter in its `infrastructure/` that calls the other context's `index.ts` and translates the result. `domain/` and `application/` never import another context (ESLint enforces this); the shared kernel is the exception.
- Event payloads are a contract too, and a stored or queued event can be read after the code that wrote it has changed. Evolve a payload only by adding optional fields; a breaking change is a new event (`RentalBookedV2`), and consumers handle every version that may still be in flight.
