# Auth0 SDK Reference Docs (Mintlify)

Proof of concept: Auth0's fragmented SDK reference sites (TypeDoc, DocFX, Javadoc, Sphinx, phpDocumentor) migrated into a single Mintlify docs site, auto-generated at build time.

## How it works

Each SDK's native doc tool runs in that SDK's repo CI and produces a machine-readable artifact. This docs repo commits (or syncs) those artifacts and references them from `docs.json` with the new `sdk` navigation division:

```json
{
  "tab": "SPA JS",
  "icon": "js",
  "sdk": {
    "format": "typedoc",
    "source": "sdk-artifacts/spa-js/typedoc.json",
    "directory": "libraries/auth0-spa-js"
  }
}
```

At build time Mintlify expands each `sdk` tab into generated MDX reference pages (classes, interfaces, methods, parameters) with navigation groups, cross-page links, and search indexing — no MDX files to maintain by hand.

Supported formats: `typedoc` (JSON export), `docfx` (ManagedReference YAML), `javadoc` (standard doclet HTML), `sphinx` (JSON builder output), `phpdoc` (structure.xml).

`source` also accepts an HTTPS URL — a single artifact file, or a zip for directory-shaped formats (a javadoc `.jar` works as-is). The Java MVC tab here pulls its javadoc jar straight from Maven Central at build time, so nothing for that SDK is committed to this repo:

```json
{
  "tab": "Java MVC",
  "sdk": {
    "format": "javadoc",
    "source": "https://repo1.maven.org/maven2/com/auth0/mvc-auth-commons/1.12.0/mvc-auth-commons-1.12.0-javadoc.jar",
    "directory": "libraries/mvc-auth-commons"
  }
}
```

The `sdk-artifacts/` directory is listed in `.mintignore` so artifacts are build inputs, not published assets.

## Regenerating the artifacts

| SDK | Tool | Command (run in the SDK repo) |
|---|---|---|
| auth0-spa-js | TypeDoc | `npx typedoc --options ./typedoc.js --readme ./README.md --json typedoc.json` |
| auth0-aspnetcore-authentication | DocFX | `dotnet restore ... -p:TargetFrameworks=net8.0 && docfx metadata docfx.json` |
| mvc-auth-commons | Javadoc | download `mvc-auth-commons-<v>-javadoc.jar` from Maven Central and unzip (or `mvn javadoc:javadoc`) |
| auth0-python | Sphinx | `python -m sphinx -b json docs/source out/json` |
| auth0-PHP | phpDocumentor | `phpdoc -d src -t out --template=xml` (v3; produces `structure.xml`) |

Gotchas found while generating these (details in each `sdk-artifacts/*/` source):

- **spa-js**: `typedoc.js` points at `./README.MD` (wrong case) — TypeDoc silently emits nothing on case-sensitive filesystems; pass `--readme ./README.md`.
- **aspnetcore**: docfx ≥2.78 ignores the legacy `"cwd"` key in `docfx.json` ("No .NET API project detected") — rename it to `"src"`. The csproj multi-targets through net10.0; pin `TargetFramework=net8.0` unless newer SDKs are installed.
- **python**: the Sphinx setup lives on the 4.x tags (e.g. `4.13.0`), not `main` (v6 is fern-generated with no `docs/`).
- **php**: phpDocumentor v3 still ships the `xml` template, but combining `--template=default --template=xml` in one run crashes; run each template separately.

## Local preview

```sh
mint dev   # from this directory (or point the client prebuild at it)
```
