# Generic bookmarks

## Working agreements

- Start with [README](README.md) and [Contributing](CONTRIBUTING.md). Read the [service contract](bookmarks/README.md) before changing a route. Use the matching MStack servelet guide when available.
- Keep the store independent of any website. Treat snapshots as opaque JSON, scope access by caller and namespace, and append migrations without rewriting existing ones.
- Leave `main` untouched. Normally start a short task branch from `origin/develop` in a separate Git worktree and open a PR into `develop`. Work directly on `develop` only for a small change the maintainer explicitly requests there. Ask before publishing unless the request already covers it. Never force-push.
- Run the smallest relevant check and report what you could not verify. Keep credentials, session data and personal content out of Git. Use synthetic data for writes.
- Add concrete follow-ups to [TODO.md](TODO.md) with enough context to resume and a clear way to tell when each is done. Update existing entries before adding duplicates.

## Independent checkout

Run Git commands from this repository's root. Verify the remote, branch, commit and working tree before editing. Fetch `origin` before publishing and inspect the full outgoing range. Stop on divergence or a rejected push. Confirm the remote SHA after pushing. Leave merges to the maintainer.

Use Go, Node.js and npm from a standalone clone. Run the exact published CLI command in [Check the service](README.md#check-the-service) from this root. The CLI provides the matching Go SDK through a generated workspace. Keep it out of `go.mod`. Keep generated Wasm and disposable databases out of Git.

## Versioning and release

1. Confirm the developer's intended CLI version and consuming applets. The service is distributed by full Git commit. Neither the CLI version, the route prefix nor the manifest protocol is a service release number. Obtain explicit versions and assess compatibility before changing any of them.
2. Run the request fixtures. For storage changes, upgrade a synthetic existing database, restart and verify caller isolation and saved items. Report downgrade limitations. For contract changes check each affected consumer with and without the service.
3. After the maintainer merges, verify the tested commit is reachable from `origin/main`. If a squash changed its identity, compare trees and recheck the integrated revision before handing out a pin. Give consumers the full SHA and CLI version. Verify the bundled Wasm and SHA-256 digest in each updated applet. Never silently follow a moving branch.
4. For a separately versioned service release, confirm the exact tag with the developer. Only the developer creates and pushes the annotated tag or publishes artifacts. Verify the target with `git ls-remote --tags origin` against the reviewed release commit (use the `^{}` line for an annotated tag). Report a missing or conflicting tag as incomplete. Never move, delete or reuse a published tag.
