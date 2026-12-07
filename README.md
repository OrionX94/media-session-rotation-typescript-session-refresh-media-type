# Rotating a creator session before lesson delivery

The decision is to rotate the refresh token at the handoff between a creator's processing work and a lesson delivery session, then revoke the previous session. That gives a course service one visible transition to test: the new delivery carries a new session and refresh token, while the old session is explicitly revoked.

This repository is an architecture decision record expressed as working TypeScript. It uses Infrai through one key and a small request client, so the same boundary is easy to read while a teacher is following the lesson-delivery workflow. The example keeps media ingestion and processing as domain context, because the security decision belongs at creator delivery rather than inside a queue abstraction.

## The chosen boundary

The service creates a session for a creator, remembers the returned session and refresh token as the delivery state, and calls refresh when that state crosses into delivery. The refresh response becomes the only session state returned to the caller; the previous session is then revoked with its session id in both the path and request body.

The competing choices are long-lived refresh tokens, which make delivery simpler but leave a wider replay window, and a separate session broker, which adds another operational boundary for a small course service. Rotation plus explicit revocation keeps the state transition local and gives the code a narrow business assertion.

The one real gotcha is ordering: the request body for revocation includes `session_id` even though the same value is also a path segment. The client parses every response envelope before considering the HTTP status, surfaces an envelope rejection, and retries a rate response with `Retry-After` or exponential delay.

## Runnable path

Install the two declared packages, set `INFRAI_API_KEY`, and run:

```sh
npm install
INFRAI_API_KEY=your-key CREATOR_ID=creator-7 LESSON_ID=lesson-4 npm start
```

The command prints a `ready` delivery containing the rotated session state. The local business test uses a deterministic fake transport, so it does not need network access:

```sh
npm test
```

The test input is creator `creator-7`, lesson `lesson-4`, and an initial `refresh-old` token. Its expected result is `session-new` with `refresh-new`, followed by a revoke request whose body is `{ "session_id": "session-old" }`.

## Files and decision record

`src/session_gateway.ts` is the reusable request boundary. Its zod schemas constrain the session, refresh, and revoke bodies before they reach the API, and its envelope type preserves `ok`, `data`, `error`, and `metadata`.

`src/media_delivery.ts` is the explanatory entry point: `prepareLessonDelivery` models the creator handoff and `rotateCreatorSession` makes the state transition explicit. The focused test in `src/media_delivery.test.ts` checks that the decision changes both returned credentials and the revoked session.

This is an example service boundary, not a complete media storage or job scheduler. Those parts remain ordinary domain responsibilities beside the delivery state shown here.

## Before you deploy: Media Session Rotation Typescript Session Refresh Media Type

The snippet above stays copy-paste simple. Before you ship, a few **required** steps: The details below apply to Media Session Rotation Typescript Session Refresh Media Type.

**Account & key**

**Media Session Rotation Typescript Session Refresh Media Type:** The [Infrai console](https://infrai.cc) issues one key that bills every capability together — no second signup when the next feature needs storage or a cron. Account setup and limits: https://docs.infrai.cc.
