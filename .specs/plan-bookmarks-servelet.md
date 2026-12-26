# Plan: the shared bookmarks servelet

Problem ID: shared-bookmarks-and-ai
Problem: One folder-based bookmark store for every applet, and an X applet built around it
Spirit animal: 🦫 Beaver

The initial implementation is complete. For current setup use the [build instructions](../README.md#check-the-service) and [route contract](../bookmarks/README.md). The service builds independently of any consuming applet.

## Decided

| Question | Decision |
| --- | --- |
| Servelet id and directory | `bookmarks`, in `bookmarks/` at the repository root |
| Service id the applets use | `library` (not `bookmarks`: each applet already has a database under the service id `bookmarks` with its own migrations applied, and the new servelet needs an empty one) |
| Old data | Not imported. The user chose to start fresh |
| Framework | Go standard library router, `--framework default` |
| Answer shape | The resource itself; errors through `servelet.Fail` |
| Search | `LIKE` over lower-cased text. No FTS until a measurement asks for it |

## Maintenance checks

- Run the Moksha CLI from the repository root as shown in the README. The health route and [request fixtures](../bookmarks/checks.json) exercise the compiled module.
- Keep folders, bookmarks, pagination and search within the caller's namespace. Check revision conflicts before retrying a write.
- Deleting the last folder of an item must leave the item available under `folder=unfiled`.
- Compare the schema and route table with the implementation. Preserve old migration steps and exercise upgrades with disposable data.
- When adopting a new commit, consumers should verify the packaged module and its digest against that checkout.
