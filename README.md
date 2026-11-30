# Bravo Care API (Node/Express take-home)

A take-home API built for the Bravo Care technical interview (2022), in the
nursing-shift domain: facilities post jobs, nurses get assigned to shifts, and
two shifts can be compared for time overlap.

## What it demonstrates

Not a product — a demonstration of layered architecture under a deadline:

- **Domain layer with no framework imports** — entities (`Nurse`, `Job`,
  `Shift`, `Facility`), a `Result` type for explicit failure instead of thrown
  errors, and the shift-overlap rule (threshold vs. overlap minutes) encoded in
  the entity.
- **Use cases as command/query handlers** — `CompareShiftsCommandHandler`
  orchestrates repositories and returns a view model; controllers only adapt
  HTTP.
- **Ports and adapters at the edges** — the repository interfaces live in
  `application/`, the Knex/PostgreSQL implementations in `persistence/`, an
  in-memory shift repository for tests.
- **Composition at the entry point** — `main/factories/` wires concrete
  implementations; `ExpressRouteAdapter` converts controllers into Express
  handlers.

```
domain  ←  application  ←  persistence / presentation
   ↑            ↑
   └──── main (factories wire everything) ────┘
```

## Endpoints

| Method | Path | Description |
|---|---|---|
| `GET` | `/jobs` | Jobs with their facility names (question #1) |
| `GET` | `/nurses` | Nurses not assigned to any shift |
| `POST` | `/compare-shifts` | Overlap analysis between two shift ids |

## Stack

TypeScript (strict), Node.js, Express 4, Knex + PostgreSQL (`pg`), Winston
logging, `tsconfig-paths` for the `@domain` / `@application` aliases.

## Running it

```bash
npm install
npm run build   # tsc -> dist/
npm start       # node -r tsconfig-paths/register dist/main/server.js
```

Requires a reachable PostgreSQL instance (see `compose.yaml` for a container)
and the interview schema. `npm run dev` rebuilds on change via nodemon.

## Honest status

This is a 2022 interview exercise kept as an architecture sample: no test suite
ships with it (`npm test` is a placeholder) and no auth layer exists by design
— the interviewer's questions were CRUD plus one calculation. The value here is
the layering, not the feature list.