# Swift Microservices

Packages and agent skills for Swift server backends, with an agent skill for the SwiftUI apps that
call them.

The packages give a backend its transaction boundary. Use cases run inside transactions without
importing a database driver, and PostgreSQL row-level security isolates one caller from another.

## Packages

| Package | What it offers | Built on |
| --- | --- | --- |
| [swift-persistence](https://github.com/swift-microservices/swift-persistence) | Transaction boundaries that give each unit of work the repositories it needs | Swift standard library |
| [swift-persistence-postgres](https://github.com/swift-microservices/swift-persistence-postgres) | PostgreSQL transactions with per-transaction settings for row-level security | postgres-nio |

## How they fit

**Persistence** keeps use cases independent of the database driver. A use case declares the
repository scope it needs, and the driver supplies those repositories inside a transaction.
Returning commits the transaction, and throwing rolls it back and rethrows the same error.

**PostgreSQL** is the driver. `PostgresDatabase` runs each unit of work in a transaction over a
PostgresNIO `PostgresClient`. Settings bound to the current task with `withPostgresSettings` are
applied to every transaction that task runs, so row-level security policies see who is calling.
Repositories use PostgresNIO directly.

## CI and delivery

Every repository's CI calls [ci](https://github.com/swift-microservices/ci), pinned by commit, and
nothing else. Its workflows run [swiftlang/github-workflows](https://github.com/swiftlang/github-workflows)
for soundness and tests, and add what those do not: a PostgreSQL service or private dependencies
for the tests, a check that products link neither Foundation's full library nor ICU where their
dependencies allow, and releases versioned from pull request labels. For a service, ci builds one
image per commit and deploys it to Dokploy, to staging on every push to `main` and to production by
hand for a commit staging ran.

## Conventions

- Packages use modern Swift and strict concurrency, and support Linux, including the static Linux SDK.
- Focused packages keep database drivers out of domain code.
- Every pull request carries one semver label, and releases follow from them, so consumers depend
  on versions.
- CI tests every package on Swift 6.3, 6.4, and the nightly snapshots, on x86_64 and aarch64, with
  every workflow and action pinned by commit.
- Public APIs have documentation, and tests cover the behavior each package promises.

## Contributing

Pull requests are welcome on any package. Keep changes focused and cover new behavior with tests.
See each repository for usage, contribution, and licensing details.

## Agent skills

[swift-server-skills](https://github.com/swift-microservices/swift-server-skills) is a plugin of
twelve agent skills that teach coding agents to design, build, review, and ship Swift server
backends as modular monoliths: one package, one executable, and a module per area of the business.
Each module's public API is its use case protocols, each module owns its data in Postgres under
row-level security, and processes that write into several modules are durable Temporal workflows.
The stack is Hummingbird, Postgres, Temporal and, where a cache is needed, Valkey. Ask for a plan,
a module, an endpoint, or a review, and the agent answers with the same architecture, names, and
code style every time. Its README covers installation.

[swiftui-architect](https://github.com/swift-microservices/swiftui-architect-skill) is an agent
skill that teaches coding agents to design, build, and review modular SwiftUI apps: one Swift
package per feature, split into domain, UI, and live-service targets whose boundaries the compiler
enforces, `@Observable` view models under Swift 6 strict concurrency, and native `NavigationStack`
navigation between features that never import each other. Ask for a feature, a screen, a link
between two features, a move into packages, or a review, and the agent answers with the same
structure, names, and shapes every time. Its README covers installation.

## Archived packages

These packages are archived and read-only. Their releases still resolve, so builds that depend on
them keep working:
[swift-operation-context](https://github.com/swift-microservices/swift-operation-context),
[swift-authentication](https://github.com/swift-microservices/swift-authentication),
[swift-authentication-jwt](https://github.com/swift-microservices/swift-authentication-jwt),
[swift-authentication-grpc](https://github.com/swift-microservices/swift-authentication-grpc), and
[swift-authentication-hummingbird](https://github.com/swift-microservices/swift-authentication-hummingbird).
