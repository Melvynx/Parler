# Parler web app

Keep the existing NowStack architecture for the website, account, admin and billing flows. See the parent project for desktop rules.

## Before changes

Read the matching [.agents/rules/](.agents/rules/) files, including naming, authorization, testing and verification as applicable. Inspect similar code, callers and imported helpers. Preserve unrelated changes. Read at least three relevant files before editing. Follow `changelog.md` for each change, including maintenance, under today’s `## YYYY-MM-DD` in `CHANGELOG.md`.

## Implementation

- Use TanStack Start, React, Better Auth and Convex. Keep application data in Convex. No Prisma, Postgres or mirrors unless requested. Use `@/`, `@email/` and `@convex/` aliases, never relative Convex imports. Use `@/lib/up-fetch.ts` for HTTP.
- Call `fetchAuthQuery`, `fetchAuthMutation` or `fetchAuthAction` from loaders. Use org and admin Query/Mutation/Action builders, otherwise `requireAuth`. No raw `ctx.auth`. Authenticate API routes inline and catch errors with `handleApiError`. Use indexed, bounded reads with `.withIndex()`. Avoid filter scans, unbounded collects and counting collected rows.
- Use `$param`, `(group)` and private `_components/` or `_actions/` folders. Give every route, including layouts and redirects, a custom `pendingComponent` with a matching `Skeleton`. Use shared typography, Tailwind, shadcn, `dialogManager` and TanStack Form with Convex submissions. No new React Hook Form, emojis or gradients unless explicitly requested.
- Upload only to Cloudflare R2 via `convex/files/actions.ts`.
- Keep Stripe checkout and portal in Convex actions. Mount `POST /stripe/webhook` in `convex/http.ts`. Never expose or call internal `*FromWebhook` mutations externally.
- Keep secrets in Convex. Remove transient `.env-convex` after applying it. Use the canonical `scripts/worktree-*.sh` helpers without agent-specific wrappers. Isolate deployments with `dev/<slug>`.

## Verification

Use `pnpm start-all -p <port>` for local development. For bugs, first tail `.logs/web.txt` and `.logs/convex.txt`. Verify behavior with `dev-browser` using stable page names, `page.snapshotForAI()` and screenshots. Choose applicable checks from `pnpm ts`, `pnpm lint:ci`, `pnpm test:ci`, `pnpm test:e2e:ci` and `pnpm build`. Avoid interactive `pnpm test` and `pnpm test:e2e`. Run Convex codegen for schema changes. Report skipped checks and why.

<!-- convex-ai-start -->

This project uses [Convex](https://convex.dev) as its backend.

When working on Convex code, **always read
`convex/_generated/ai/guidelines.md` first** for important guidelines on
how to correctly use Convex APIs and patterns. The file contains rules that
override what you may have learned about Convex from training data.

Convex agent skills for common tasks can be installed by running
`npx convex ai-files install`.

<!-- convex-ai-end -->
