# Registry Configuration

Typed read/write access to Windows Registry keys under `HKEY_CURRENT_USER\SOFTWARE\{AppName}`. Supports primitive values, common .NET types, structured sections, and nested objects via subkeys.

## Table of Contents

- [Quick Start](#quick-start)
- [Accessing Arbitrary Locations (IRegistryConfigFactory)](#accessing-arbitrary-locations-iregistryconfigfactory)
  - [Opening by Hive + Path](#opening-by-hive--path)
  - [Opening by Full Path String](#opening-by-full-path-string)
  - [Read-Only Access and Registry Views](#read-only-access-and-registry-views)
- [Supported Types](#supported-types)
- [How Values Are Serialized](#how-values-are-serialized)
  - [Enum Serialization](#enum-serialization)
  - [Native .NET Type Converters (TypeConverter)](#native-net-type-converters-typeconverter)
  - [Custom Converters (IRegistryValueConverter)](#custom-converters-iregistryvalueconverter)
- [Reading Values](#reading-values)
  - [Get](#get)
  - [TryGet](#tryget)
  - [GetString and GetValue](#getstring-and-getvalue)
- [Writing Values](#writing-values)
- [Sections](#sections)
  - [SetSection and GetSection (Typed)](#setsection-and-getsection-typed)
  - [Nested Sections (Automatic)](#nested-sections-automatic)
  - [RegistrySection Attribute (Explicit Override)](#registrysection-attribute-explicit-override)
  - [GetSection (Child IRegistryConfig)](#getsection-child-iregistryconfig)
- [Utility Methods](#utility-methods)
- [Full Example](#full-example)
- [Lifecycle & Handle Ownership](#lifecycle--handle-ownership)
- [API Reference](#api-reference)

## Quick Start

`IRegistryConfig` is automatically registered at `HKCU\SOFTWARE\{AppName}`. No explicit setup is needed -- just inject it.

```csharp
using Fenestra.Wpf;
using Fenestra.Windows;
using Microsoft.Extensions.DependencyInjection;
using System.Windows;
using System.Windows.Controls;

public partial class App : FenestraApp
{
    protected override void Configure(WpfFenestraBuilder builder)
    {
        builder.RegisterWindows();
    }

    protected override Window CreateMainWindow(IServiceProvider services)
    {
        return services.GetRequiredService<MainWindow>();
    }
}

public class MainWindow : Window
{
    private readonly IRegistryConfig _config;

    public MainWindow(IRegistryConfig config)
    {
        _config = config;
        Title = "Registry Demo";
        Width = 400;
        Height = 200;

        _config.Set("LastOpened", DateTime.UtcNow);
        _config.Set("LaunchCount", (_config.Get<int>("LaunchCount")) + 1);

        var count = _config.Get<int>("LaunchCount");
        var lastOpened = _config.Get<DateTime>("LastOpened");

        Content = new TextBlock
        {
            Text = $"Launch #{count}, last opened: {lastOpened:g}",
            Margin = new Thickness(10)
        };
    }
}
```

This writes to `HKCU\SOFTWARE\{AppName}\LaunchCount` and `HKCU\SOFTWARE\{AppName}\LastOpened`.

## Accessing Arbitrary Locations (IRegistryConfigFactory)

The auto-registered `IRegistryConfig` is scoped to `HKCU\SOFTWARE\{AppName}`. When you need to read from or write to *any* other registry location -- a different hive (`HKLM`, `HKCR`, `HKU`, `HKCC`), a Windows system key, or a third-party vendor key -- inject `IRegistryConfigFactory` instead.

The factory is registered automatically alongside `IRegistryConfig`. Every instance it returns is a full `IRegistryConfig`, so all the APIs documented below (`Get`, `Set`, sections, attributes, etc.) work identically.

> **Remember to dispose.** Unlike the auto-registered `IRegistryConfig`, instances created by the factory own their underlying `RegistryKey` handle. Wrap them in a `using` block or call `Dispose()` explicitly.

### Opening by Hive + Path

```csharp
using Fenestra.Windows;
using Fenestra.Windows.Services;
using Microsoft.Win32;

public class ProductLister
{
    private readonly IRegistryConfigFactory _factory;

    public ProductLister(IRegistryConfigFactory factory)
    {
        _factory = factory;
    }

    public IEnumerable<string> GetInstalledProducts()
    {
        using var uninstall = _factory.Open(
            RegistryHive.LocalMachine,
            @"SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall",
            writable: false);

        if (uninstall is null) yield break;

        foreach (var productKey in uninstall.GetSections())
        {
            using var product = uninstall.GetSection(productKey);
            var name = product?.GetString("DisplayName");
            if (!string.IsNullOrEmpty(name))
                yield return name!;
        }
    }
}
```

Use `OpenOrCreate` when you want the key to be created if it does not exist yet:

```csharp
using var vendorKey = _factory.OpenOrCreate(
    RegistryHive.CurrentUser,
    @"SOFTWARE\Contoso\SharedSettings");

vendorKey.Set("LastSync", DateTime.UtcNow);
```

### Opening by Full Path String

For convenience, both `Open` and `OpenOrCreate` accept a single string that starts with a hive prefix. Short names (`HKCU`, `HKLM`, `HKCR`, `HKU`, `HKCC`) and long names (`HKEY_CURRENT_USER`, etc.) are both supported, as are forward or backward slashes.

```csharp
// HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion
using var winNt = _factory.Open(
    @"HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion",
    writable: false);

var productName = winNt?.GetString("ProductName");
var buildLab    = winNt?.GetString("BuildLab");

// Long form works too
using var hklmRoot = _factory.Open("HKEY_LOCAL_MACHINE", writable: false);
string[] topLevelKeys = hklmRoot?.GetSections() ?? Array.Empty<string>();
```

Passing just a hive prefix (with no subkey) opens the hive root, which is useful when enumerating top-level keys.

### Read-Only Access and Registry Views

`Open` takes a `writable` parameter (default `true`). Pass `false` when reading keys the current user is not allowed to modify (most of `HKLM`, for example) to avoid `SecurityException`.

For interop scenarios where you need to bypass WOW64 redirection -- for instance, a 32-bit process reading a key written by a 64-bit installer -- pass an explicit `RegistryView`:

```csharp
using var key64 = _factory.Open(
    RegistryHive.LocalMachine,
    @"SOFTWARE\Contoso\Agent",
    writable: false,
    view: RegistryView.Registry64);

using var key32 = _factory.Open(
    RegistryHive.LocalMachine,
    @"SOFTWARE\Contoso\Agent",
    writable: false,
    view: RegistryView.Registry32);
```

## Supported Types

All types below are transparently converted to and from registry values.

| .NET Type | Registry Kind | Storage Format |
|---|---|---|
| `int` | `DWORD` | 32-bit integer |
| `uint` | `DWORD` | Unsigned, stored as unchecked int |
| `short` | `DWORD` | Cast to int |
| `ushort` | `DWORD` | Cast to int |
| `byte` | `DWORD` | Cast to int |
| `sbyte` | `DWORD` | Cast to int |
| `bool` | `DWORD` | `1` for true, `0` for false |
| `long` | `QWORD` | 64-bit integer |
| `ulong` | `QWORD` | Unsigned, stored as unchecked long |
| `string` | `String` | Direct string value |
| `byte[]` | `Binary` | Raw binary data |
| `Enum` | `DWORD` or `String` | Underlying int value (default) or member name -- see [Enum Serialization](#enum-serialization) |
| `Guid` | `String` | Format `"D"` (e.g., `"a1b2c3d4-..."`) |
| `DateTime` | `String` | ISO 8601 round-trip (`"O"` format) |
| `DateTimeOffset` | `String` | ISO 8601 round-trip (`"O"` format) |
| `TimeSpan` | `String` | Constant format (`"c"`, e.g., `"01:30:00"`) |
| `float` | `String` | Round-trip format (`"R"`) |
| `double` | `String` | Round-trip format (`"R"`) |
| `decimal` | `String` | Invariant culture string |
| `Version` | `String` | e.g., `"1.2.3.4"` |
| `Uri` | `String` | Absolute URI string |

## How Values Are Serialized

The registry itself only stores a handful of native value kinds -- `DWORD`, `QWORD`, `String`, `Binary`, and so on. It has no concept of a .NET object. So every value you pass to `Set` (or that lives on a section property) is run through a conversion pipeline before it touches the registry, and the reverse pipeline runs when you read it back.

Conversion is attempted in this order, and the **first** stage that can handle the type wins:

1. **Custom converters** (`IRegistryValueConverter`) -- consulted first, so they can override *anything*, including a built-in type.
2. **Built-in types** -- everything in the [Supported Types](#supported-types) table, mapped to a fixed `RegistryValueKind`.
3. **Native .NET `TypeConverter`** -- the standard C# `System.ComponentModel` fallback for any remaining type.

If none of the three can handle the type, `Set`/`Get` throws `NotSupportedException`.

The values stored by stages 2 and 3 always use the **invariant culture** so the data round-trips regardless of the machine's regional settings.

### Enum Serialization

By default an `Enum` is stored as its underlying **numeric** value in a `DWORD`. You can switch to storing the **member name** as a `REG_SZ` string -- handy when you want the registry to be human-readable, or when the enum's numeric values may be reordered across versions.

Set `EnumStorage` on the options via the `ConfigureRegistry` hook:

```csharp
protected override void Configure(WpfFenestraBuilder builder)
{
    builder.RegisterWindows();
    builder.ConfigureRegistry(o => o.EnumStorage = EnumStorageMode.Name);
}
```

`EnumStorageMode` has three values:

| Mode | Write | Read |
|---|---|---|
| `Numeric` (default) | Underlying int → `DWORD` | Numeric value |
| `Name` | Member name → `REG_SZ` | Name match is **case-sensitive** |
| `NameIgnoreCase` | Member name → `REG_SZ` (identical to `Name`) | Name match is **case-insensitive** |

`Name` and `NameIgnoreCase` write **exactly the same** value -- the member name with its original casing (e.g. `"Dark"`). The two modes differ **only on read**: `NameIgnoreCase` tolerates a stored name whose casing does not match the member (e.g. `"dark"`), while `Name` requires an exact match.

```csharp
public enum AppTheme { Light, Dark, System }

// EnumStorageMode.Name
_config.Set("Theme", AppTheme.Dark);  // stored as REG_SZ "Dark"
var theme = _config.Get<AppTheme>("Theme");  // AppTheme.Dark
```

**Reads accept either representation regardless of the mode.** A value written as a name still reads back when the config is in `Numeric` mode, and a value written as a number still reads back in `Name` mode -- so existing numeric data keeps working after you switch to name storage. The mode only controls how new values are *written* and whether name parsing ignores case.

### Native .NET Type Converters (TypeConverter)

A type that is **not** in the built-in table is still supported automatically -- with no extra registration -- as long as it has a `System.ComponentModel.TypeConverter` that can convert to and from `string`. This is the native C# mechanism (the `[TypeConverter(typeof(...))]` attribute) used throughout the .NET ecosystem.

When Fenestra reaches this stage it calls `TypeDescriptor.GetConverter(type)` and:

- **Writing:** stores `converter.ConvertToInvariantString(value)` as a `REG_SZ`.
- **Reading:** rebuilds the value with `converter.ConvertFromInvariantString(str)`.

```csharp
using System.ComponentModel;

[TypeConverter(typeof(PointConverter))] // native C# attribute
public readonly struct Point
{
    public int X { get; }
    public int Y { get; }
    public Point(int x, int y) { X = x; Y = y; }
}

public sealed class PointConverter : TypeConverter
{
    public override bool CanConvertFrom(ITypeDescriptorContext? c, Type t) => t == typeof(string);
    public override bool CanConvertTo(ITypeDescriptorContext? c, Type t)   => t == typeof(string);

    public override object? ConvertFrom(ITypeDescriptorContext? c, CultureInfo? ci, object value)
    {
        var parts = ((string)value).Split(',');
        return new Point(int.Parse(parts[0]), int.Parse(parts[1]));
    }

    public override object? ConvertTo(ITypeDescriptorContext? c, CultureInfo? ci, object? value, Type t)
    {
        var p = (Point)value!;
        return $"{p.X},{p.Y}";
    }
}
```

```csharp
_config.Set("Origin", new Point(3, 4)); // stored as REG_SZ "3,4"
var origin = _config.Get<Point>("Origin");
```

The converter must support `string` in **both** directions. If it can only convert one way, that direction falls through to `NotSupportedException`.

### Custom Converters (IRegistryValueConverter)

When you need full control -- a compact on-disk format, a type whose `TypeConverter` you cannot modify, or overriding how a *built-in* type is stored -- register an `IRegistryValueConverter`. These run **before** the built-in table and the `TypeConverter` fallback, in both directions.

```csharp
public interface IRegistryValueConverter
{
    bool CanConvert(Type type);   // does this converter handle the type?
    object ToRegistry(object value); // CLR -> registry-storable value
    object ToClr(object raw);        // registry value -> CLR
}
```

- **`CanConvert(Type)`** -- the converter owns its compatibility rule. Return `true` for the types it handles: an exact match, `typeof(Base).IsAssignableFrom(type)` to also cover subclasses and interface implementations, an open generic, an attribute check -- whatever you need.
- **`ToRegistry(value)`** -- return any value the built-in pipeline already understands (`string`, `int`, `byte[]`, …). You do **not** pick the `RegistryValueKind`; it is inferred from what you return (`string` → `REG_SZ`, `int` → `DWORD`, `byte[]` → `REG_BINARY`, …).
- **`ToClr(raw)`** -- rebuild your type from the raw registry value.

Register converters with the `ConfigureRegistry` hook on the Windows builder:

```csharp
protected override void Configure(WpfFenestraBuilder builder)
{
    builder.RegisterWindows();
    builder.ConfigureRegistry(o => o.Converters.Add(new DivisionInfoRegistryConverter()));
}
```

A converter can also bridge an existing native `TypeConverter` -- handy when you want the compact string form but the type is used somewhere the automatic fallback does not fit:

```csharp
public sealed class DivisionInfoRegistryConverter : IRegistryValueConverter
{
    private static readonly DivisionInfoConverter _c = new();

    public bool CanConvert(Type type) => type == typeof(DivisionInfo);
    public object ToRegistry(object value) => _c.ConvertToProvider(value); // -> "num;op"
    public object ToClr(object raw)        => _c.ConvertFromProvider(raw);  // -> DivisionInfo
}
```

**Rules and behavior:**

- Converters take precedence over both the built-in types and the `TypeConverter` fallback.
- When several converters match a type, the **first one registered** wins.
- Resolution is cached per type, so the match runs at most once per type.
- Converters apply everywhere values are converted: `Set`/`Get`, typed sections (`SetSection`/`GetSection<T>`), and child `IRegistryConfig` sections -- the registered set propagates down the whole section tree.
- **Loop guard:** if `ToRegistry` returns a value of the *same* type it received, an `InvalidOperationException` is thrown, since no registry kind can be inferred from it.

## Reading Values

### Get

Returns the typed value, or `default` if the key does not exist. Throws on conversion failure.

```csharp
int count = _config.Get<int>("LaunchCount");
// count => 0 if "LaunchCount" does not exist

string? name = _config.Get<string>("UserName");
// name => null if "UserName" does not exist

bool darkMode = _config.Get<bool>("DarkMode");
// darkMode => false if "DarkMode" does not exist
```

### TryGet

Returns `false` if the value does not exist or conversion fails. Never throws.

```csharp
if (_config.TryGet<Guid>("SessionId", out var sessionId))
{
    // sessionId => the stored Guid
}
else
{
    // key does not exist or is not a valid Guid
}
```

### GetString and GetValue

Convenience methods for raw access.

```csharp
string? theme = _config.GetString("Theme", defaultValue: "System");
// theme => "System" if "Theme" does not exist

object? raw = _config.GetValue("SomeKey", defaultValue: 42);
// raw => the registry value as-is, or 42 if not found
```

## Writing Values

`Set()` writes a value. Pass `null` to delete the value.

```csharp
_config.Set("UserName", "Alice");
_config.Set("MaxRetries", 3);
_config.Set("EnableFeatureX", true);
_config.Set("SessionId", Guid.NewGuid());
_config.Set("Timeout", TimeSpan.FromMinutes(5));
_config.Set("AppVersion", new Version(2, 1, 0));

// Delete a value
_config.Set("UserName", null);
```

## Sections

Sections map to registry subkeys. They let you organize settings into logical groups.

### SetSection and GetSection (Typed)

Write and read all public properties of an object as values in a subkey.

```csharp
using Fenestra.Wpf;
using Fenestra.Windows;
using Microsoft.Extensions.DependencyInjection;
using System.Windows;
using System.Windows.Controls;

public partial class App : FenestraApp
{
    protected override void Configure(WpfFenestraBuilder builder)
    {
        builder.RegisterWindows();
    }

    protected override Window CreateMainWindow(IServiceProvider services)
    {
        return services.GetRequiredService<MainWindow>();
    }
}

public class DisplaySettings
{
    public int Width { get; set; }
    public int Height { get; set; }
    public bool Fullscreen { get; set; }
    public double Zoom { get; set; }
}

public class MainWindow : Window
{
    private readonly IRegistryConfig _config;

    public MainWindow(IRegistryConfig config)
    {
        _config = config;
        Title = "Sections Demo";
        Width = 400;
        Height = 200;

        var settings = new DisplaySettings
        {
            Width = 1920,
            Height = 1080,
            Fullscreen = true,
            Zoom = 1.25
        };
        _config.SetSection("Display", settings);
        // Writes to HKCU\SOFTWARE\{AppName}\Display\Width, Height, Fullscreen, Zoom

        var loaded = _config.GetSection<DisplaySettings>("Display");
        // loaded.Width => 1920
        // loaded.Height => 1080
        // loaded.Fullscreen => true
        // loaded.Zoom => 1.25

        Content = new TextBlock
        {
            Text = $"{loaded.Width}x{loaded.Height}, Fullscreen={loaded.Fullscreen}, Zoom={loaded.Zoom}",
            Margin = new Thickness(10)
        };
    }
}
```

Use `TryGetSection` for safe reading:

```csharp
if (_config.TryGetSection<DisplaySettings>("Display", out var display))
{
    // display is populated
}
else
{
    // subkey does not exist
}
```

### Nested Sections (Automatic)

Nested objects are stored as subkeys **automatically** -- no attribute required. When a property's type is a complex class or struct (anything the value pipeline cannot store as a single registry value), the framework recurses into it and maps it to a subkey. This enables hierarchical configuration out of the box.

A type is treated as a **single value** (not a section) when it is:

- a primitive, `enum`, `string`, `byte[]`, or `decimal`;
- `Guid`, `DateTime`, `DateTimeOffset`, `TimeSpan`, `Version`, or `Uri`;
- handled by a registered custom converter (see [Custom Value Converters](#custom-value-converters)); or
- convertible to/from `string` via a `TypeConverter`.

Everything else -- a plain class or struct with a public parameterless constructor -- becomes a nested section.

### RegistrySection Attribute (Explicit Override)

`[RegistrySection]` is now **optional**. Use it only to force a type to be treated as a section when it would otherwise be stored as a value -- for example a struct that also exposes a string `TypeConverter`. It never hurts to keep it on existing section types as documentation of intent.

```csharp
using Fenestra.Wpf;
using Fenestra.Windows;
using Microsoft.Extensions.DependencyInjection;
using System.Windows;
using System.Windows.Controls;

public partial class App : FenestraApp
{
    protected override void Configure(WpfFenestraBuilder builder)
    {
        builder.RegisterWindows();
    }

    protected override Window CreateMainWindow(IServiceProvider services)
    {
        return services.GetRequiredService<MainWindow>();
    }
}

[RegistrySection]
public class ProxySettings
{
    public string Host { get; set; } = string.Empty;
    public int Port { get; set; }
    public bool Enabled { get; set; }
}

[RegistrySection]
public class CacheSettings
{
    public int MaxSizeMb { get; set; }
    public TimeSpan Ttl { get; set; }
}

public class NetworkConfig
{
    public string BaseUrl { get; set; } = string.Empty;
    public int TimeoutSeconds { get; set; }
    public ProxySettings Proxy { get; set; } = new();
    public CacheSettings Cache { get; set; } = new();
}

public class MainWindow : Window
{
    private readonly IRegistryConfig _config;

    public MainWindow(IRegistryConfig config)
    {
        _config = config;
        Title = "RegistrySection Demo";
        Width = 500;
        Height = 200;

        var networkConfig = new NetworkConfig
        {
            BaseUrl = "https://api.example.com",
            TimeoutSeconds = 30,
            Proxy = new ProxySettings
            {
                Host = "proxy.corp.local",
                Port = 8080,
                Enabled = true
            },
            Cache = new CacheSettings
            {
                MaxSizeMb = 512,
                Ttl = TimeSpan.FromHours(2)
            }
        };

        _config.SetSection("Network", networkConfig);
        // Registry layout:
        //   HKCU\SOFTWARE\{AppName}\Network\BaseUrl = "https://api.example.com"
        //   HKCU\SOFTWARE\{AppName}\Network\TimeoutSeconds = 30
        //   HKCU\SOFTWARE\{AppName}\Network\Proxy\Host = "proxy.corp.local"
        //   HKCU\SOFTWARE\{AppName}\Network\Proxy\Port = 8080
        //   HKCU\SOFTWARE\{AppName}\Network\Proxy\Enabled = 1
        //   HKCU\SOFTWARE\{AppName}\Network\Cache\MaxSizeMb = 512
        //   HKCU\SOFTWARE\{AppName}\Network\Cache\Ttl = "02:00:00"

        var loaded = _config.GetSection<NetworkConfig>("Network");

        Content = new TextBlock
        {
            Text = $"URL: {loaded.BaseUrl}\n"
                 + $"Timeout: {loaded.TimeoutSeconds}s\n"
                 + $"Proxy: {loaded.Proxy.Host}:{loaded.Proxy.Port} (enabled={loaded.Proxy.Enabled})\n"
                 + $"Cache: {loaded.Cache.MaxSizeMb}MB, TTL={loaded.Cache.Ttl}",
            Margin = new Thickness(10)
        };
    }
}
```

In the example above `ProxySettings` and `CacheSettings` would be detected as sections even without `[RegistrySection]`, since they are complex classes the value pipeline cannot serialize. The attribute is kept here only to document intent. A complex type that is *neither* a storable value *nor* has a parameterless constructor falls through to the value pipeline and throws `NotSupportedException` on conversion -- add a custom converter or a parameterless constructor.

### GetSection (Child IRegistryConfig)

Get a child `IRegistryConfig` wrapping a subkey for direct key-value operations.

```csharp
using (var pluginsConfig = _config.GetSection("Plugins", createIfNotExists: true))
{
    if (pluginsConfig != null)
    {
        pluginsConfig.Set("EditorPlugin", true);
        pluginsConfig.Set("ThemePlugin", false);
        pluginsConfig.Set("Version", new Version(1, 0, 0));

        var editorEnabled = pluginsConfig.Get<bool>("EditorPlugin");
        // editorEnabled => true
    }
}
```

When `createIfNotExists` is `false` (the default), the method returns `null` if the subkey does not exist.

## Utility Methods

```csharp
// Check if a value exists
bool hasUser = _config.Exists("UserName");

// List all value names in the current key
string[] names = _config.GetValueNames();
// names => ["LaunchCount", "LastOpened", "UserName", ...]

// List all subkey names
string[] sections = _config.GetSections();
// sections => ["Display", "Network", "Plugins", ...]

// Delete a subkey and all its values
bool deleted = _config.DeleteSection("Plugins");
// deleted => true if "Plugins" existed and was removed
```

## Full Example

A settings class with nested sections, demonstrating the complete lifecycle: write, read, check existence, and clean up.

```csharp
using Fenestra.Wpf;
using Fenestra.Windows;
using Microsoft.Extensions.DependencyInjection;
using System;
using System.Windows;
using System.Windows.Controls;

public partial class App : FenestraApp
{
    protected override void Configure(WpfFenestraBuilder builder)
    {
        builder.RegisterWindows();
    }

    protected override Window CreateMainWindow(IServiceProvider services)
    {
        return services.GetRequiredService<MainWindow>();
    }
}

public enum AppTheme { Light, Dark, System }

[RegistrySection]
public class WindowPreferences
{
    public int Left { get; set; }
    public int Top { get; set; }
    public int Width { get; set; }
    public int Height { get; set; }
    public bool Maximized { get; set; }
}

public class AppSettings
{
    public string UserName { get; set; } = string.Empty;
    public AppTheme Theme { get; set; }
    public bool ShowNotifications { get; set; }
    public DateTime LastLogin { get; set; }
    public Version AppVersion { get; set; } = new(1, 0, 0);
    public WindowPreferences MainWindow { get; set; } = new();
}

public class MainWindow : Window
{
    private readonly IRegistryConfig _config;

    public MainWindow(IRegistryConfig config)
    {
        _config = config;
        Title = "Full Registry Example";
        Width = 500;
        Height = 300;

        var panel = new StackPanel { Margin = new Thickness(10) };

        var saveBtn = new Button { Content = "Save Settings" };
        saveBtn.Click += (_, _) => SaveSettings();
        panel.Children.Add(saveBtn);

        var loadBtn = new Button { Content = "Load Settings", Margin = new Thickness(0, 5, 0, 0) };
        loadBtn.Click += (_, _) => LoadSettings(panel);
        panel.Children.Add(loadBtn);

        var deleteBtn = new Button { Content = "Delete Settings", Margin = new Thickness(0, 5, 0, 0) };
        deleteBtn.Click += (_, _) =>
        {
            _config.DeleteSection("Settings");
            Title = "Settings deleted.";
        };
        panel.Children.Add(deleteBtn);

        Content = panel;
    }

    private void SaveSettings()
    {
        var settings = new AppSettings
        {
            UserName = "Alice",
            Theme = AppTheme.Dark,
            ShowNotifications = true,
            LastLogin = DateTime.UtcNow,
            AppVersion = new Version(2, 5, 1),
            MainWindow = new WindowPreferences
            {
                Left = 100,
                Top = 50,
                Width = 1280,
                Height = 720,
                Maximized = false
            }
        };

        _config.SetSection("Settings", settings);
        // Registry layout:
        //   HKCU\SOFTWARE\{AppName}\Settings\UserName = "Alice"
        //   HKCU\SOFTWARE\{AppName}\Settings\Theme = 1  (Dark as DWORD)
        //   HKCU\SOFTWARE\{AppName}\Settings\ShowNotifications = 1
        //   HKCU\SOFTWARE\{AppName}\Settings\LastLogin = "2026-04-04T..."
        //   HKCU\SOFTWARE\{AppName}\Settings\AppVersion = "2.5.1"
        //   HKCU\SOFTWARE\{AppName}\Settings\MainWindow\Left = 100
        //   HKCU\SOFTWARE\{AppName}\Settings\MainWindow\Top = 50
        //   HKCU\SOFTWARE\{AppName}\Settings\MainWindow\Width = 1280
        //   HKCU\SOFTWARE\{AppName}\Settings\MainWindow\Height = 720
        //   HKCU\SOFTWARE\{AppName}\Settings\MainWindow\Maximized = 0

        Title = "Settings saved.";
    }

    private void LoadSettings(StackPanel panel)
    {
        if (!_config.TryGetSection<AppSettings>("Settings", out var settings) || settings == null)
        {
            Title = "No settings found.";
            return;
        }

        var output = new TextBlock
        {
            TextWrapping = TextWrapping.Wrap,
            Margin = new Thickness(0, 10, 0, 0),
            Text = $"User: {settings.UserName}\n"
                 + $"Theme: {settings.Theme}\n"
                 + $"Notifications: {settings.ShowNotifications}\n"
                 + $"Last Login: {settings.LastLogin:g}\n"
                 + $"Version: {settings.AppVersion}\n"
                 + $"Window: {settings.MainWindow.Width}x{settings.MainWindow.Height} "
                 + $"at ({settings.MainWindow.Left},{settings.MainWindow.Top}), "
                 + $"Maximized={settings.MainWindow.Maximized}"
        };

        if (panel.Children.Count > 3)
            panel.Children.RemoveAt(3);
        panel.Children.Add(output);

        Title = "Settings loaded.";
    }
}
```

## Lifecycle & Handle Ownership

Under the hood every `IRegistryConfig` holds a live `RegistryKey` OS handle. Knowing when that handle is opened, who owns it, and when it is released avoids leaks and "key is closed" errors.

### 1. Registration (application startup)

`WindowsFenestraBuilder` wires the registry services into DI:

- **`IRegistryConfig`** is registered as a singleton through a **factory delegate** -- it is *lazy*. Nothing opens the registry at registration time.
- **`IRegistryConfigFactory`** is registered as a singleton instance. Its constructor only stores the converter options; it performs **no registry I/O**.
- **AppGuid persistence** runs only when no `GuidAttribute` supplied a stable app guid. In that single case it creates a short-lived `RegistryConfigService`, reads or writes the `AppGuid` value, and disposes it immediately. This is the *only* eager registry access during startup, and it exists because the toast activation CLSID must stay stable across launches.

An app that never resolves `IRegistryConfig` and ships a `GuidAttribute` performs **zero** registry I/O at boot.

### 2. First resolve (lazy open)

The first time something resolves `IRegistryConfig` -- your own injection, or the default `RegistryWindowPositionStorage` -- the factory delegate runs **once** (singleton) and constructs the service:

- `Platform.EnsureWindows()` guards the platform.
- `Registry.CurrentUser.CreateSubKey(@"SOFTWARE\{AppName}", writable: true)` opens or creates the key and the service keeps the handle for its lifetime.
- The converter registry is built from the configured options.

### 3. Operations

`Set`, `Get`, `Exists`, `GetValueNames`, and friends all act on the already-open handle -- each call goes straight to the OS (there is no in-memory value cache). Every operation is guarded by a disposed check, so calling into a disposed `IRegistryConfig` throws `ObjectDisposedException`.

### 4. Sections and child handles

Sections come in two flavors with **different ownership**:

- **`GetSection<T>` / `SetSection` / `TryGetSection`** open the subkey inside an internal `using` block -- the handle is opened and closed *within the call*. Nothing to dispose.
- **`GetSection(string, createIfNotExists)`** returns a **child `IRegistryConfig`** wrapping the subkey. It shares the parent's options and converter registry (so the resolution cache is shared down the tree), and it **owns its subkey handle** -- the caller must dispose it.

### 5. Disposal and persistence

| Instance | Owns handle? | Who disposes |
|---|---|---|
| Root `IRegistryConfig` (DI singleton) | Yes | The DI container at app shutdown |
| `IRegistryConfigFactory` results (`Open` / `OpenOrCreate`) | Yes | **You** -- wrap in `using` |
| `GetSection(name, …)` child | Yes | **You** -- wrap in `using` |
| `GetSection<T>` / `SetSection` internals | No (self-closed) | n/a |

`Dispose()` releases only the **in-memory handle**. The key and its values remain on disk and **persist across runs** -- that is the whole point of registry storage, and why the persisted `AppGuid` gives the app a stable identity.

### Thread safety

`RegistryKey` is not thread-safe and the service adds no locking. Sharing a single `IRegistryConfig` across threads that write concurrently requires external synchronization.

## API Reference

### IRegistryConfig

| Method | Description |
|---|---|
| `Set(string name, object? value)` | Writes a value. Pass `null` to delete. |
| `Get<T>(string name)` | Returns typed value or `default` if not found. Throws on conversion failure. |
| `TryGet<T>(string name, out T? value)` | Safe read. Returns `false` if not found or conversion fails. |
| `GetString(string name, string? defaultValue?)` | Returns string value or default. |
| `GetValue(string name, object? defaultValue?)` | Returns raw registry value or default. |
| `GetSection<T>(string sectionName)` | Reads all properties of `T` from a subkey. Complex-typed properties are read recursively as nested sections (automatic; `[RegistrySection]` optional). |
| `TryGetSection<T>(string sectionName, out T? value)` | Safe section read. Returns `false` if subkey does not exist. |
| `SetSection(string sectionName, object section)` | Writes all readable properties into a subkey. Complex-typed properties are written recursively as nested sections (automatic; `[RegistrySection]` optional). |
| `GetSection(string sectionName, bool createIfNotExists?)` | Returns a child `IRegistryConfig` wrapping the subkey, or `null`. |
| `Exists(string name)` | Returns `true` if the value exists. |
| `GetValueNames()` | Returns all value names in the current key. |
| `GetSections()` | Returns all subkey names. |
| `DeleteSection(string sectionName)` | Deletes a subkey tree. Returns `false` if it did not exist. |
| `Dispose()` | Releases the underlying registry key handle. |

> **Note:** `IRegistryConfig` is automatically registered in the DI container at `HKCU\SOFTWARE\{AppName}`. The `{AppName}` is resolved from the assembly's `Product` attribute or the `UseAppName()` / `UseAppInfo()` builder configuration.

### IRegistryConfigFactory

| Method | Description |
|---|---|
| `OpenOrCreate(RegistryHive hive, string keyPath, RegistryView view?)` | Opens or creates a key under the given hive. Always writable. |
| `Open(RegistryHive hive, string keyPath, bool writable?, RegistryView view?)` | Opens an existing key under the given hive. Returns `null` if it does not exist. |
| `OpenOrCreate(string fullPath, RegistryView view?)` | Opens or creates a key from a full path like `HKCU\SOFTWARE\MyApp`. |
| `Open(string fullPath, bool writable?, RegistryView view?)` | Opens an existing key from a full path. Returns `null` if it does not exist. |

Accepted hive prefixes for the full-path overloads: `HKCU` / `HKEY_CURRENT_USER`, `HKLM` / `HKEY_LOCAL_MACHINE`, `HKCR` / `HKEY_CLASSES_ROOT`, `HKU` / `HKEY_USERS`, `HKCC` / `HKEY_CURRENT_CONFIG`. Forward slashes are normalized to backslashes, and leading separators are ignored. Passing just a hive prefix (no subkey) opens the hive root.

> **Note:** `IRegistryConfigFactory` is registered as a singleton in the DI container by `WindowsFenestraBuilder`. Every `IRegistryConfig` instance returned by the factory owns its underlying registry handle -- dispose it when you are done.
