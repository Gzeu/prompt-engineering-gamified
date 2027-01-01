# CI audit — prompt-engineering-gamified

Last detected failure: build: Error: Could not find Prisma Schema that is required for this command.

## Verification checklist
- `permissions: contents: read` in workflow
- `cache:` only when a lockfile is committed (npm / pnpm / yarn / pip / Cargo.lock)
- Build and test commands match the detected stack (TypeScript)
- No secrets in env; no dependency upgrade before CI is green

## Local reproduction
```
npm install
```
