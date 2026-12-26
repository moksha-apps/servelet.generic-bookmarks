# Generic bookmarks

An Android applet can save a story, file it in several folders and find it later while offline. This Go servelet runs as WebAssembly inside the applet. It stores data in local SQLite and needs no network service.

[Routes and data model](bookmarks/README.md) · [Implementation notes](.specs/plan-bookmarks-servelet.md)

## Check the service

Review the pinned source and its dependencies before running the service. Both the check and the local runner execute trusted code in Node without a time limit. The check discards its database. The local runner keeps it between runs. Neither supplies an applet caller, so check ownership in the applet separately.

Install Go, Node.js and npm. From this repository root, check the service with the published Moksha 0.12.0 CLI.

```sh
npm exec --yes --package=@nirvanacp/cli@0.12.0 -- moksha servelet check bookmarks
```

For a local platform build, set `MOKSHA_HOME` to a prepared [Moksha checkout](https://github.com/nirvanacp/moksha) at the same version and run `node "$MOKSHA_HOME/cli/moksha/bin/moksha.mjs" servelet check bookmarks`.

The CLI supplies the Go SDK through a generated Go workspace. Leave the SDK out of `go.mod`. The check builds `bookmarks/dist/servelet.wasm` and exercises [the request fixtures](bookmarks/checks.json). Use a disposable database. Keep the generated module out of Git.

## How an applet uses it

1. Pin a clean checkout of this repository in the consuming build. Use the same CLI version for the check and the consuming build.
2. Declare the services capability and a service ID such as `library` in moksha.json. Package the checked bookmarks/dist/servelet.wasm as `moksha-services/library.wasm` in the Android assets. Write its SHA-256 digest to `moksha-services/library.wasm.sha256` as 64 lowercase hexadecimal characters without a newline. Verify both packaged files.
3. Pick a namespace for the library and send requests under `/v1/namespaces/<namespace>/` using the service's `request` operation.

Each native installation owns a local SQLite database for the applet and service ID. Standalone and Lite have separate bookmarks, even when both bundle the same code. The optional Runtime does not synchronize these stores. Clearing an app's data or uninstalling it removes its local library.

The host supplies the caller ID. Inside a database, a namespace owned by another caller returns `404 NAMESPACE_NOT_FOUND` on reads and `409 NAMESPACE_TAKEN` on creation. Append migrations in schema.go. Check existing data before shipping an upgrade because older code may reject the migrated schema.

## Namespaces

A namespace is one library: its folders, its bookmarks and nothing else. Nothing crosses a namespace: a folder id, an item id and a folder name are unique only inside their namespace.

| Example | Namespace | Use |
| --- | --- | --- |
| Single library | `reading` | One list of saved stories |
| Per account | `reading:sample` | One reader's folders and notes |

Choose a stable namespace and call `PUT /v1/namespaces/<id>` before storing the first item. Keep account ownership in the calling applet. A change of display name must never hand a library to somebody else. The store treats the supplied snapshot as opaque JSON.

## Contributing

Start with [the contribution guide](CONTRIBUTING.md). See [project instructions](AGENTS.md) for local conventions and [open follow-ups](TODO.md) for work that still needs verification.
