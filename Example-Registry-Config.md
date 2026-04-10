# Registry Configuration

> **Windows only.** Stores application settings in the Windows Registry under `HKCU\Software\{AppName}`. Registered automatically — no builder call needed.

## Basic Usage

```csharp
using Fenestra.Windows;

public class SettingsViewModel
{
    private readonly IRegistryConfig _config;

    public SettingsViewModel(IRegistryConfig config)
    {
        _config = config;
    }

    public void SaveSettings()
    {
        _config.Set("Theme", "Dark");
        _config.Set("FontSize", 14);
        _config.Set("ShowWelcome", true);
    }

    public void LoadSettings()
    {
        var theme = _config.GetString("Theme", "Light");           // Default: "Light"
        var fontSize = _config.Get<int>("FontSize") ?? 12;         // Default: 12
        var showWelcome = _config.Get<bool>("ShowWelcome") ?? true; // Default: true
    }
}
```

## Sections (Nested Keys)

```csharp
// Stored under HKCU\Software\{AppName}\Window
var window = _config.GetSection("Window", createIfNotExists: true)!;
window.Set("Width", 800);
window.Set("Height", 600);

var width = window.Get<int>("Width") ?? 1024;
```

## Delete Values

```csharp
_config.Set("Theme", null);         // Remove a single value
_config.DeleteSection("Window");    // Remove an entire subkey
```

## Enumerate

```csharp
var keys = _config.GetValueNames();       // All value names in root
var sections = _config.GetSections();     // All subkey names
```
