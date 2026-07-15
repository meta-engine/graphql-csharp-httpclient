# Changelog

See the [NuGet versions page](https://www.nuget.org/packages/MetaEngine.CSharp.GraphQL.HttpClient.Tool#versions-body-tab) for the full version history.

## 1.0.1

### Bug Fixes

- **`--error-handling` keeps the success check for uncategorized status codes.** With error handling enabled, status codes that weren't explicitly categorized (400, 409, 422, 429 after retries, ...) fell through and the error body was deserialized as if it were a success payload. Those codes now surface as errors.
- **`--documentation` comments bind to their member.** A property carrying both a doc comment and a `[JsonPropertyName]` attribute emitted the `/// <summary>` between the attribute and the property, leaving it orphaned. The doc comment now renders above the attributes.
- **Consistent indentation in generated client methods.** Some query/mutation client method bodies were dedented; all generated client code is now uniformly indented.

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
