# Application Guidelines - SDKWork Doctor PC

## SDKWORK Soul

Read `../../../sdkwork-specs/SOUL.md` before executing tasks in this application root.

## SDKWORK Standards

Canonical specs path from this root: `../../../sdkwork-specs/README.md`.

## Application Identity

The repository manifest `../../agent.app.config.json` owns application identity; this root owns the PC browser surface declared by `APP_PC_ARCHITECTURE_SPEC.md`.

## Local Dictionary Structure

- `specs/`: app-root component contract.
- `packages/`: core, commons, shell, care, and diagnostics packages.
- `config/browser/`: checked-in runtime-env examples per profile.
- `etc/`: deployment profile binding.
- `src/`: bootstrap and route composition only.

## Spec Resolution Order

1. This file. 2. `../../agent.app.config.json`. 3. `specs/component.spec.json` and package specs. 4. Global specs through `../../../sdkwork-specs/README.md`.

## Required Specs By Task Type

PC renderer changes load `APP_PC_ARCHITECTURE_SPEC.md` and `APP_PC_REACT_UI_SPEC.md`. Any TypeScript change loads `TYPESCRIPT_CODE_SPEC.md`; UI changes load `FRONTEND_CODE_SPEC.md`, `FRONTEND_SPEC.md`, and `UI_ARCHITECTURE_SPEC.md`. Runtime-env or base-URL changes load `APP_RUNTIME_ENV_SPEC.md` and `BROWSER_RUNTIME_ENV_SPEC.md`.

## Build, Test, and Verification

Run `pnpm typecheck`, `pnpm test`, and `pnpm build` from this root, or the root repository commands.

## Agent Execution Rules

Keep business behavior in capability packages. Do not construct SDK clients in UI packages. Do not deep-import another package's `src/`.

## Human Review Rules

Request review before changing route ownership, SDK boundaries, runtime-env shape, or deployment profile behavior.

<!-- SDKWORK-TENANT-IDENTITY-STANDARD: v1 -->
## Tenant Identity Is Server-Resolved (API_SPEC §10, FRONTEND_SPEC §6)

The caller's tenant and organization are resolved by the server from the verified credential.
A client does not choose them.

- A client MUST NOT supply `tenantId`, `organizationId`, `tenant_id`, `organization_id`,
  `X-Tenant-Id`, or an equivalent value to identify **the caller's own** tenant or organization.
  Ordinary business traffic is authenticated by `Authorization` and `Access-Token` alone; the
  server resolves ambient scope from those credentials. Passing the caller's own tenant id is a
  defect even when the server would verify it, because it creates a second tenant authority that
  disagrees across surfaces — a desktop WebView and a browser tab hold separate token stores — and
  then fails closed for reasons unrelated to the request.
- A client MUST NOT decode a JWT to obtain `tenant_id`, `organization_id`, `user_id`, or any
  authorization-bearing claim and send it as request context. A tenant value the server
  *projected* into a session response MAY be read for display, but it is not a credential.
- The only permitted client-supplied tenant and organization ids are **target** ids of an
  administration operation: tenant or organization CRUD, cross-tenant membership, installation or
  application provisioning, or an organization-scoped business resource the caller is explicitly
  authorized to act in. Those operations are `backend-admin` or platform scoped, declare a
  platform/cross-tenant permission, and are verified server-side; a caller lacking the permission
  is rejected with `40301`/`40303`, never silently defaulted to a scope.
- When a client cannot resolve a tenant projection, it MUST still send the request with its
  credential and let the server resolve scope or reject it. A client-side throw before dispatch is
  a defect: it makes routing, account-group selection, and mock accounts unreachable and surfaces
  as "the request was never sent".

Authority: `../../../sdkwork-specs/API_SPEC.md` section 10, `../../../sdkwork-specs/FRONTEND_SPEC.md` section 6.

Verification (from the repository root):

```bash
node ../../../sdkwork-specs/tools/check-api-operation-patterns.mjs --workspace .
node ../../../sdkwork-specs/tools/sync-agent-tenant-identity-standard.mjs --root . --check
```

The first fails when a protected contract declares a current-tenant selector; the second fails
when this block is out of date.
<!-- /SDKWORK-TENANT-IDENTITY-STANDARD: v1 -->
