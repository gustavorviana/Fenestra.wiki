# Window Position Persistence

> **Automatic.** Window position storage is registered by default using the Windows Registry. No builder call needed — just implement the marker interface.

Saves and restores window position, size, and state (maximized, normal) across application restarts. Data is stored under `HKCU\Software\{AppName}\WindowState\{WindowKey}`.

## Usage

Implement the `IRememberWindowState` marker interface on any window that should persist its position:

```csharp
using Fenestra.Core;
using System.Windows;

public partial class MainWindow : Window, IRememberWindowState
{
    public MainWindow()
    {
        InitializeComponent();
    }
}
```

That's it. The framework automatically saves position, size, and window state on close and restores them on next launch.

## What Gets Persisted

| Property | Type | Description |
|----------|------|-------------|
| `Left` | `double` | Left edge position |
| `Top` | `double` | Top edge position |
| `Width` | `double` | Window width |
| `Height` | `double` | Window height |
| `State` | `int` | Window state (normal, minimized, maximized) |

## Custom Storage Backend

By default, positions are stored in the Windows Registry via `IRegistryConfig`. You can replace this with any storage backend (JSON file, database, etc.) by implementing `IWindowPositionStorage` and registering it on the builder:

```csharp
using Fenestra.Core;
using Fenestra.Core.Models;
using System.Text.Json;

public class JsonWindowPositionStorage : IWindowPositionStorage
{
    private readonly string _basePath;

    public JsonWindowPositionStorage()
    {
        _basePath = Path.Combine(
            Environment.GetFolderPath(Environment.SpecialFolder.LocalApplicationData),
            "MyApp", "WindowState");

        Directory.CreateDirectory(_basePath);
    }

    public WindowPositionData? Load(string key)
    {
        var file = Path.Combine(_basePath, $"{key}.json");
        if (!File.Exists(file)) return null;

        var json = File.ReadAllText(file);
        return JsonSerializer.Deserialize<WindowPositionData>(json);
    }

    public void Save(string key, WindowPositionData data)
    {
        var file = Path.Combine(_basePath, $"{key}.json");
        var json = JsonSerializer.Serialize(data);
        File.WriteAllText(file, json);
    }

    public void Delete(string key)
    {
        var file = Path.Combine(_basePath, $"{key}.json");
        if (File.Exists(file)) File.Delete(file);
    }
}
```

Then register it on the builder:

```csharp
var builder = FenestraApplication.CreateBuilder();
builder.UseWindowsPositionStorage<JsonWindowPositionStorage>();
builder.UseMainWindow<MainWindow>();
builder.RegisterWindows();

var app = builder.Build();
app.Run();
```

## API Reference

### `IWindowPositionStorage` (in `Fenestra.Core`)

| Member | Description |
|--------|-------------|
| `WindowPositionData? Load(string key)` | Loads saved position for the window key, or `null` if not found. |
| `void Save(string key, WindowPositionData data)` | Saves position data under the window key. |
| `void Delete(string key)` | Deletes saved position for the window key. |

### Builder

| Method | Description |
|--------|-------------|
| `UseWindowsPositionStorage<T>()` | Replaces the default registry-based storage with a custom `IWindowPositionStorage` implementation. |
