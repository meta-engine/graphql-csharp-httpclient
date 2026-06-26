# Changelog

See the [NuGet versions page](https://www.nuget.org/packages/MetaEngine.CSharp.GraphQL.HttpClient.Tool#versions-body-tab) for the full version history.

## 1.0.0

- Initial release — C# code generation from a GraphQL schema (SDL), distributed as a dotnet tool
- **`HttpClient` services** — typed query, mutation, and subscription clients
- **`System.Text.Json` models** — typed required/optional members, standalone enum types
- `--documentation` — XML doc comments from GraphQL SDL descriptions
- `--fragments` — reusable named fragments for object-type selections
- `--oneof-inputs` — idiomatic `@oneOf` tagged-union input types
- `--custom-scalar` — map GraphQL custom scalars to .NET types
- `--subscription-url` — WebSocket subscription endpoint path
- `--middleware` — `ApiDelegatingHandler` + `ServiceCollectionExtensions` for DI
- `--bearer-auth`, `--basic-auth`, `--custom-header`, `--retries`, `--error-handling`
- `--options-threshold`, `--include-types`, `--clean`, `--verbose`
