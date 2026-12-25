# OctoFit Tracker architecture

OctoFit Tracker is a three-tier application for a school fitness program. The starter code includes API contracts and intentionally incomplete implementation points so you can use GitHub Copilot agent mode in a test-driven loop.

![Three-tier OctoFit architecture](../.github/images/octofit-architecture.svg)

## Tier boundaries

- **Presentation tier**: React 19, Vite, React Router, Bootstrap, and a shared API client in `octofit-tracker/frontend/src`.
- **Logic tier**: Express and TypeScript routes/services in `octofit-tracker/backend/src` expose `/api/*` behavior on port `8000`.
- **Data tier**: Mongoose models and seed data in `octofit-tracker/backend/src/models` and `src/scripts/seed.ts` persist to MongoDB on port `27017`.

## Ports and environment rules

- MongoDB: `27017`
- Express API: `8000`
- Vite frontend: `5173`
- The browser calls relative `/api` paths. Vite proxies them to `http://localhost:8000`, so the unauthenticated API port stays private in Codespaces. `VITE_API_BASE_URL` can override the base URL.

## API contract

| Capability | Method and path | Expected behavior |
| --- | --- | --- |
| Activity tracking | `GET /api/activities`, `POST /api/activities` | List and create valid activity records. POST accepts `userId`, `teamId`, `type`, and `minutes`; `userId` and `teamId` must be well-formed IDs for an existing user and team; otherwise respond with a deliberate 4xx (never a 500 from a cast error). A created activity stores the submitted `user`, `team`, `type`, and `minutes` plus computed `points` and `occurredAt`. |
| Teams | `GET /api/teams`, `POST /api/teams` | List and create teams with members. Created and listed teams keep the submitted `name` and `mascot`. Reject a team without a name with `400`. |
| Leaderboard | `GET /api/leaderboard` | Return teams ordered by the sum of their activity points, highest first. Each entry has `teamName`, `totalPoints`, and a 1-based `rank`. |
| Workout suggestions | `GET /api/workouts/suggestions/:userEmail` | Recommend workouts from recent activity patterns for the matching seeded user's email address. The first suggestion's `focus` matches that user's goal or recent activity, with a `reason` explaining why. An email with no matching user returns a deliberate 4xx (for example, `404`). |

## Implementation decisions

Record your plan here before editing code.

- Presentation tier decision: Keep React 19 + Vite + React Router. All HTTP goes through the shared API client using relative `/api` paths (Vite proxies to port 8000; `VITE_API_BASE_URL` overrides). Each capability (activities, teams, leaderboard, workouts) gets a page/route that shows loading, empty, and error states. No business logic in components.
- Logic tier decision: Express routes stay thin. Validation and computation live in small service functions (points calculation, leaderboard aggregation, workout selection) so they can be tested without HTTP. Every route returns a deliberate status code: 400 for malformed input, 404 for a well-formed ID or email that matches nothing, 201 for creates. A shared error handler ensures a Mongoose cast or validation error is never a 500.
- Data tier decision: Mongoose models enforce the contract with `required` rules, so invalid documents fail `validateSync()`: User (`name`, `email`, `fitnessGoal`), Team (`name`, `mascot`, `members` array of User refs), Activity (`user`, `team`, `type`, `minutes`, `points`, `occurredAt`), Workout (`title`, `focus`, `minutes`, `difficulty`). Seeding stays idempotent (that test already passes).
- Activity tracking approach: POST reads `userId`, `teamId`, `type`, `minutes`. Check `mongoose.isValidObjectId` first (400), confirm the user and team exist (404), require `type` and a positive numeric `minutes` (400). Compute `points` from type and minutes on the server, set `occurredAt` to now, and store `user`/`team`. GET lists activities.
- Team management approach: POST requires a non-empty `name` (400 otherwise) and `mascot`, accepts optional member IDs (validated the same way), and returns 201. GET lists teams with their members populated.
- Leaderboard approach: One MongoDB aggregation: group activities by `team`, sum `points`, look up the team name, sort by `totalPoints` descending, then assign a 1-based `rank` in code. Teams with no activity are decided in the tests/seed data (see open question below).
- Workout suggestions approach: Look up the user by `:userEmail` (404 if none). Summarize recent activity by type and minutes. Choose the focus from the dominant recent activity pattern, falling back to the user's `fitnessGoal`. Return suggestions with the matching focus first, each with a `reason` string that references the user's activity (for example, "Based on your recent running activity, ..."). The tests require the reason to match `/run|endurance|activity/i`.

Open questions to settle by reading the tests/seed data, not guessing:
- The points formula (the leaderboard test expects totals of 35 and 25).
- Whether zero-activity teams appear on the leaderboard.
- How "recent" is defined for suggestions.

## Test plan

Record the commands you run and what each failure means.

- Data-tier command: `npm run test:data --prefix octofit-tracker/backend`. Failures mean a Mongoose schema is missing a `required` rule or has the wrong field name.
- API command: `npm run test:api --prefix octofit-tracker/backend`. A 501 means the route is still a stub. A 500 means missing input handling. A wrong body means a logic bug in the service function.
- Frontend command: `npm test --prefix octofit-tracker/frontend`. Failures mean a component or API client call doesn't match the API contract.
- Backend build command: `npm run build --prefix octofit-tracker/backend`. Failures are TypeScript type errors.
- Frontend build command: `npm run build --prefix octofit-tracker/frontend`. Failures are type or import errors.

Baseline before implementation: backend 8 failed / 1 passed (the passing test is the idempotent seed check). Frontend baseline: 15 failed / 0 passed (every route renders an "Implementation pending" placeholder; the tests expect loading/empty/error states, with API failures announced via `role="alert"`).

Implementation order, rerunning the matching test command after each step:
1. Models and validation (data tests).
2. Activity and team routes (API tests).
3. Leaderboard aggregation.
4. Workout suggestions.
5. Frontend wiring, then both builds.