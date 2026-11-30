# MetaEngine GraphQL C# HttpClient

<!-- metaengine:distribution -->
[Package guide](https://www.metaengine.eu/packages/graphql-csharp-httpclient) · [.NET tool on NuGet](https://www.nuget.org/packages/MetaEngine.CSharp.GraphQL.HttpClient.Tool) · [NuGet engine](https://www.nuget.org/packages/MetaEngine.CSharp.GraphQL.HttpClient)

## Pinned MetaEngine CLI

For `graphql/csharp-httpclient` on linux-arm64, linux-x64, osx-arm64, osx-x64, win-x64, install the MetaEngine CLI into your project. Commit the npm lockfile with the generator configuration.

```sh
npm install --save-dev --save-exact @metaengine/cli@0.1.1
```

Use the repository-local `./node_modules/.bin/metaengine` command.
<!-- /metaengine:distribution -->

[![NuGet version](https://img.shields.io/nuget/v/MetaEngine.CSharp.GraphQL.HttpClient.Tool.svg)](https://www.nuget.org/packages/MetaEngine.CSharp.GraphQL.HttpClient.Tool/)
[![NuGet downloads](https://img.shields.io/nuget/dt/MetaEngine.CSharp.GraphQL.HttpClient.Tool.svg)](https://www.nuget.org/packages/MetaEngine.CSharp.GraphQL.HttpClient.Tool/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

**Generate idiomatic C# clients and models from a GraphQL schema (SDL).**

`HttpClient`-based query/mutation/subscription services and `System.Text.Json` models — typed, with optional XML docs, named fragments, `@oneOf` inputs, custom scalars, retries, auth, and DI-ready middleware.

> Distributed as a **.NET tool** — `dotnet tool install` and run it from the command line. No project reference, no MSBuild wiring; it uses the .NET SDK you already have.

---

## Quick Links

- **NuGet Package**: [MetaEngine.CSharp.GraphQL.HttpClient.Tool](https://www.nuget.org/packages/MetaEngine.CSharp.GraphQL.HttpClient.Tool)
- **Website**: [metaengine.eu](https://www.metaengine.eu)

---

## Features

- ✅ **Native dotnet tool** - `dotnet tool install` and run; no project reference, no build-time wiring
- ✅ **`HttpClient` services** - Typed query, mutation, and subscription clients
- ✅ **`System.Text.Json` models** - Records/classes with typed required vs optional members and standalone enums
- ✅ **XML docs** - Optional `/// <summary>` doc comments from GraphQL SDL descriptions
- ✅ **Named fragments** - Optional reusable `...TypeFields` fragment spreads for object-type selections
- ✅ **`@oneOf` inputs** - Optional idiomatic tagged-union input types
- ✅ **Custom scalars** - Map GraphQL custom scalars to .NET types
- ✅ **Subscriptions** - WebSocket-based subscription client
- ✅ **Auth & resilience** - Bearer/basic auth, custom headers, retries with exponential backoff
- ✅ **Type Filtering** - Generate only the types you need
- ✅ **Options Object** - Collapse long argument lists into an options object past a threshold

---

## Installation

```bash
# Global (available everywhere)
dotnet tool install -g MetaEngine.CSharp.GraphQL.HttpClient.Tool

# Or pin it to a repo (local tool manifest)
dotnet new tool-manifest        # once per repo
dotnet tool install MetaEngine.CSharp.GraphQL.HttpClient.Tool
```

---

## Requirements

- **.NET SDK 8.0** or later — the same toolchain you use to build C#. The tool runs on any platform .NET supports (Linux, macOS, Windows).

---

## Quick Start

```bash
metaengine-graphql-csharp-httpclient <input> <output> <namespace> [options]
```

### Recommended Setup

```bash
metaengine-graphql-csharp-httpclient ./schema.graphql ./Generated Shop.Client \
  --documentation \
  --fragments
```

### More Examples

```bash
# Map a custom scalar + enable retries
metaengine-graphql-csharp-httpclient schema.graphql ./Generated Shop.Client \
  --custom-scalar DateTime=System.DateTime --retries 3

# Resilient client with auth + DI middleware + WebSocket subscriptions
metaengine-graphql-csharp-httpclient schema.graphql ./Generated Shop.Client \
  --bearer-auth API_TOKEN --middleware --subscription-url /graphql
```

---

## CLI Options

| Argument / Option | Description | Default |
|---|---|---|
| `input` *(required)* | GraphQL schema (SDL) file path or inline SDL content | - |
| `output` *(required)* | Output directory for generated C# files | - |
| `namespace` *(required)* | Root namespace for the generated client and models | - |
| `--options-threshold <n>` | Argument count at which an operation switches to an options object | `4` |
| `--documentation` | Generate XML doc comments from GraphQL SDL descriptions | `false` |
| `--middleware` | Generate middleware infrastructure (`ApiDelegatingHandler` + `ServiceCollectionExtensions`) | `false` |
| `--error-handling` | Enable smart error handling based on HTTP status semantics | `false` |
| `--bearer-auth [env-var]` | Bearer token from an env var (default `API_TOKEN`); adds an `Authorization` header | - |
| `--basic-auth` | Basic auth from env vars (`API_USERNAME` / `API_PASSWORD`) | `false` |
| `--retries [max-attempts]` | Enable retries with exponential backoff; optional value sets max attempts | - |
| `--custom-header <name=env-var>` | Static header from an env var. Repeatable | - |
| `--subscription-url <path>` | Path appended to the WebSocket base URL for GraphQL subscriptions | `/graphql` |
| `--fragments` | Emit reusable named fragments for object-type selections | `false` |
| `--oneof-inputs` | Generate idiomatic `@oneOf` input types (tagged-union inputs) | `false` |
| `--custom-scalar <GraphQLScalar=DotNetType>` | Map a GraphQL custom scalar to a fully-qualified .NET type (e.g. `DateTime=System.DateTime`). Repeatable | - |
| `--include-types <types>` | Only generate these GraphQL types (comma-separated type names) | - |
| `--clean` | Clean the destination directory before generating | `false` |
| `--verbose` | Enable verbose logging | `false` |

---

## Generated Code Structure

```
output/
  ├── Models/                    # One file per GraphQL type (System.Text.Json)
  │   ├── User.cs                # public class User { ... }
  │   ├── Role.cs                # standalone enum type
  │   └── ...
  ├── Client/                    # Query / mutation / subscription services
  │   ├── QueryClient.cs         # all query operations
  │   ├── MutationClient.cs      # all mutation operations
  │   └── SubscriptionClient.cs  # WebSocket subscription operations
  └── BaseHttpClient.cs          # shared HTTP + WebSocket plumbing
```

*(Client files are generated only for the operation roots your schema defines.)*

---

## Support

- **Issues**: [GitHub Issues](https://github.com/meta-engine/graphql-csharp-httpclient/issues)
- **Email**: info@metaengine.eu
- **Website**: [metaengine.eu](https://www.metaengine.eu)

---

## License

MIT License - see [LICENSE](./LICENSE) file for details.

---

## About This Repository

This is the **documentation and issue tracking repository** for MetaEngine GraphQL C# HttpClient. The package is published to [NuGet.org](https://www.nuget.org/packages/MetaEngine.CSharp.GraphQL.HttpClient.Tool).

Source code is proprietary, but the package is free to use under the MIT license.
