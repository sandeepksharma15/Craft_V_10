# Craft Library V10

Craft is an opinionated collection of reusable .NET 10 libraries for building web applications. The solution groups common pieces by responsibility, from domain models and data access through ASP.NET Core APIs and Blazor UI.

## What’s inside

| Area | Modules and responsibilities |
| --- | --- |
| Core | Domain abstractions, extensions and general-purpose utilities |
| Data access | EF Core repositories and QuerySpec for typed filtering, sorting, paging and projection |
| Infrastructure | Configuration, caching, logging, files, email, notifications and background jobs |
| Web and UI | ASP.NET Core controllers, middleware, HTTP services and OpenAPI helpers, plus Blazor components and builders |

## Build from source

Install the .NET 10 SDK. See [global.json](global.json) for the SDK version and roll-forward policy. From the repository root, run:

```sh
dotnet restore Craft_V_10.sln
dotnet build Craft_V_10.sln --no-restore
```

Library projects live in [1. Source](1.%20Source). Unit tests and integration tests have their own folders in the solution.

## Start exploring

- [Quick reference](5.%20Docs/QUICK_REFERENCE.md)
- [Architecture diagram](5.%20Docs/ARCHITECTURE_DIAGRAM.md)
- [QuerySpec examples](1.%20Source/2.%20Data%20Access/Craft.QuerySpec/README.md)
- [Contributing](CONTRIBUTING.md)

Craft is released under the [MIT license](LICENSE).
