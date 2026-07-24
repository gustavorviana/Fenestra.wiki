# File Extensions

Resolve human-readable metadata for file extensions -- the kind of type description the OS shows in a file browser (`.txt` -> "Text Document", `.png` -> "PNG Image") -- and turn it into ready-to-use file-dialog filters.

This is an **OS-neutral abstraction**. Fenestra is Windows-first today, but the design is a base meant to extend to other operating systems: the contract lives in `Fenestra.Core`, and each platform library registers its own native provider. Where no native provider exists, a managed fallback keeps the feature working in a degraded-but-functional form on any OS.

## Table of Contents

- [Quick Start](#quick-start)
- [How It Works](#how-it-works)
  - [The Provider Contract](#the-provider-contract)
  - [Provider Selection per OS](#provider-selection-per-os)
  - [The Managed Fallback](#the-managed-fallback)
- [Building Dialog Filters](#building-dialog-filters)
- [Extension Normalization](#extension-normalization)
- [Adding a Provider for Another OS](#adding-a-provider-for-another-os)
- [API Reference](#api-reference)

## Quick Start

`IFileExtensionProvider` is registered automatically -- the Windows shell-backed provider on Windows, the managed fallback elsewhere. Just inject it.

```csharp
public class MyService
{
    private readonly IFileExtensionProvider _extensions;

    public MyService(IFileExtensionProvider extensions)
    {
        _extensions = extensions;
    }

    public void Show()
    {
        string desc = _extensions.GetDescription(".txt");  // "Text Document" (Windows)
        FileExtensionInfo info = _extensions.GetInfo(".png"); // { Extension = "png", Description = "PNG Image" }
    }
}
```

Both methods accept any common form: `"txt"`, `".txt"`, `"*.txt"`, or `"*"` (all files).

## How It Works

The registry stores no type descriptions -- they come from the operating system's shell. Fenestra wraps that behind a single contract so consumers never touch native code, and so the behavior is consistent across platforms.

### The Provider Contract

```csharp
namespace Fenestra.Core;

public interface IFileExtensionProvider
{
    string GetDescription(string extension);   // ".txt" -> "Text Document"
    FileExtensionInfo GetInfo(string extension); // normalized token + description
}
```

`GetInfo` returns a [`FileExtensionInfo`](Registry-Config) value type -- a normalized extension token plus its resolved description -- which is exactly what a file dialog filter needs.

### Provider Selection per OS

The provider is chosen at application build time:

| Situation | Registered provider |
|---|---|
| Core app, no platform library | `FallbackFileExtensionProvider` (managed) |
| Windows app (`WindowsFenestraBuilder`) | `WindowsFileExtensionProvider` (shell-backed) |
| macOS / Linux (future) | their native provider, registered by their builder |

`Fenestra.Core` registers the managed fallback by default (via `TryAddSingleton`). Each platform builder then **replaces** it with its native provider. On Windows that is `WindowsFileExtensionProvider`, backed by the shell `SHGetFileInfo` API.

### The Managed Fallback

`FallbackFileExtensionProvider` is pure managed code with no OS dependency. It maps a table of common extensions (documents, images, archives, media, scripts, …) to descriptions and returns a generic `"{EXT} File"` for anything else; `"*"` becomes `"All Files"`.

It serves two roles:

1. The **default** provider for non-Windows / Core-only apps.
2. The **degradation path** inside a native provider. `WindowsFileExtensionProvider` calls the shell, but if the shell returns nothing (an unregistered extension) or the process is not actually on Windows, it falls back to the managed description instead of returning an empty string.

Windows results are cached per extension, so the shell is queried at most once per extension.

## Building Dialog Filters

`GetInfo` pairs naturally with the [dialog service](Dialog-Service). Resolve descriptions for the extensions you accept and hand the `FileExtensionInfo[]` to the open/save options:

```csharp
var options = new OpenFileDialogOptions
{
    Title = "Open image",
    Extensions = new[]
    {
        _extensions.GetInfo(".png"),
        _extensions.GetInfo(".jpg"),
        FileExtensionInfo.All, // "All Files (*.*)"
    }
};
```

The dialog service turns each `FileExtensionInfo` into a `Description|*.ext` filter entry.

## Extension Normalization

Both providers normalize input through `FileExtensionInfo.NormalizeExtension`, which produces the bare, lowercase token that dialog filters expect:

| Input | Normalized |
|---|---|
| `"txt"` | `"txt"` |
| `".txt"` | `"txt"` |
| `"*.PNG"` | `"png"` |
| `"*"`, `"*.*"`, `".*"`, `""` | `"*"` |

The wildcard token `"*"` always resolves to "All Files".

## Adding a Provider for Another OS

The abstraction exists so OS-dependent features can be extended without touching Core or any consumer. To add, say, a Linux provider:

1. Implement `IFileExtensionProvider` in the Linux library (e.g. reading `/etc/mime.types` or shelling out to `xdg-mime`). Compose a `FallbackFileExtensionProvider` for graceful degradation, exactly like the Windows one.
2. In that library's builder, replace the default registration:

```csharp
services.Replace(ServiceDescriptor.Singleton<IFileExtensionProvider, LinuxFileExtensionProvider>());
```

That is the whole contract. Consumers keep injecting `IFileExtensionProvider` and are unaffected by which OS they run on.

## API Reference

### IFileExtensionProvider (`Fenestra.Core`)

| Member | Description |
|---|---|
| `GetDescription(string extension)` | Human-readable type description, or a generic label if unknown. |
| `GetInfo(string extension)` | A `FileExtensionInfo` with the normalized token and resolved description. |

### FileExtensionInfo (`Fenestra.Core.Models`)

| Member | Description |
|---|---|
| `Extension` | Bare extension token, no leading dot (e.g. `"txt"`, `"*"`). |
| `Description` | Human-readable description. |
| `All` | Shared filter matching all files (`"*"`, "All Files"). |
| `NormalizeExtension(string)` | Static. Normalizes any input to the bare lowercase token. |

### Implementations

| Type | Assembly | Backing |
|---|---|---|
| `FallbackFileExtensionProvider` | `Fenestra.Core` | Managed table + generic labels |
| `WindowsFileExtensionProvider` | `Fenestra.Windows` | Shell `SHGetFileInfo`, cached, fallback-composed |

> **Note:** the provider is registered automatically by the builder -- the managed fallback in core, replaced by the native provider in each platform library. Inject `IFileExtensionProvider`; do not construct providers directly.
