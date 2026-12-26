# Generic bookmarks

## Working agreements

- Start with [README](README.md) and [Contributing](CONTRIBUTING.md). Read the [service contract](bookmarks/README.md) before changing a route. Use the matching MStack servelet guide when available.
- Keep the store independent of any website. Treat snapshots as opaque JSON, scope access by caller and namespace, and append migrations without rewriting existing ones.
- Leave `main` untouched. Normally start a short task branch from `origin/develop` in a separate Git worktree and open a PR into `develop`. Work directly on `develop` only for a small change the maintainer explicitly requests there. Ask before publishing unless the request already covers it. Never force-push.
- Run the smallest relevant check and report what you could not verify. Keep credentials, session data and personal content out of Git. Use synthetic data for writes.
- Add concrete follow-ups to [TODO.md](TODO.md) with enough context to resume and a clear way to tell when each is done. Update existing entries before adding duplicates.
