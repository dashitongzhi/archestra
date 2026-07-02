---
title: Local Development Troubleshooting
category: Development
order: 2
---

## Local development troubleshooting

Use these checks when `tilt up` does not reach a usable local platform.

## Preflight checks

Run commands from the `platform/` directory unless a command says otherwise.

```bash
node --version
pnpm --version
kubectl config current-context
kubectl get nodes
tilt doctor
```

Expected results:

- Node.js is between v18 and v24.
- pnpm is v8 or newer.
- `kubectl get nodes` shows a ready local cluster.
- `tilt doctor` does not report missing Docker, Kubernetes, or filesystem watch support.

## Tilt starts but services stay pending

If resources remain pending in the Tilt UI:

1. Confirm that Docker Desktop, Kind, or OrbStack is running.
2. Confirm that `kubectl config current-context` points to your local cluster, not a shared or production cluster.
3. Check pod status with `kubectl get pods -n archestra-dev`.
4. Open the failing resource in the Tilt UI at <http://localhost:10350> and inspect its build or runtime logs.
5. Re-trigger only the failed resource with `tilt trigger <resource-name>` after fixing the cause.

## Frontend or backend is unreachable

The local frontend should be available at <http://localhost:3000> and the backend at <http://localhost:9000>.

```bash
curl -I http://localhost:3000
curl -I http://localhost:9000
```

If a port is already in use, stop the conflicting process or change the process using that port before restarting Tilt.

## Dependency install issues

The repository disables install scripts by default for security. If a native package fails because its install script did not run, rebuild only that package:

```bash
pnpm rebuild <package-name>
```

Use `pnpm rebuild` for all packages only when you have confirmed that multiple native dependencies need their install scripts.

## Code changes are not reflected

When hot reload appears stuck:

1. Check the relevant Tilt resource logs with `tilt logs pnpm-dev-frontend` or `tilt logs pnpm-dev-backend`.
2. Re-trigger the resource with `tilt trigger pnpm-dev-frontend` or `tilt trigger pnpm-dev-backend`.
3. Verify that the file was changed under `platform/`; commands run from the repository root can miss workspace-relative assumptions.

## Before opening a development PR

Run the smallest validation that matches the change:

```bash
pnpm lint
pnpm type-check
pnpm test
```

For documentation-only changes, at minimum run `git diff --check` to catch trailing whitespace and malformed patch output.
