# Splash Screen

A splash screen is shown before the main window while the app performs its startup work -- loading settings, opening a database, authenticating a user, pre-warming caches, etc. Fenestra provides a ready-to-use `SplashScreenBase` with a themed card visual, or you can supply your own XAML. Progress is reported through a typed channel so services anywhere in the app can push status updates to the same UI.

> **Platform:** WPF (Fenestra.Windows.Wpf). The splash feature is opt-in via `UseSplashScreen<T>()` on the builder.

## Table of Contents

- [How It Works](#how-it-works)
- [Quick Start](#quick-start)
- [LoadAsync and SplashStatus](#loadasync-and-splashstatus)
- [Customization (Dependency Properties)](#customization-dependency-properties)
- [Cancellation and the Close Button](#cancellation-and-the-close-button)
- [Reporting Progress from Other Services](#reporting-progress-from-other-services)
- [Observing Progress (Logging / Telemetry)](#observing-progress-logging--telemetry)
- [Using Custom XAML](#using-custom-xaml)
- [Full Example](#full-example)
- [API Reference](#api-reference)

## How It Works

The Fenestra startup pipeline runs the splash to completion **before** it creates or shows the main window. Concretely:

1. The host is built and DI is ready.
2. If a splash type was registered via `UseSplashScreen<T>()`, it is resolved from DI (so it can receive services via constructor injection).
3. `SplashScreenBase` calls `Show()`, then invokes your `LoadAsync` override inside a try/finally.
4. Your loading logic reports status via `IProgress<SplashStatus>`; the base class marshals the updates to the UI thread and forwards them to the Fenestra pipeline's observer channel.
5. When `LoadAsync` returns, the splash is closed in the `finally` block and the pipeline proceeds to the main window.
6. If the user clicks the close button (when enabled) or the app is shutting down, the `CancellationToken` passed to `LoadAsync` is signaled. `SplashScreenBase` then throws `OperationCanceledException` after the splash closes, which tells the pipeline to tear the app down instead of opening the main window.

The splash runs on a nested WPF dispatcher frame, so it renders and responds to input while `LoadAsync` is awaiting asynchronous work. No thread hopping is required on your part -- progress reports are marshaled for you.

## Quick Start

Two steps: derive a class from `SplashScreenBase` and call `UseSplashScreen<T>()` on the builder.

```csharp
using Fenestra.Core;
using Fenestra.Wpf.Services;
using System.Windows.Media;

public class MySplash : SplashScreenBase
{
    public MySplash()
    {
        AppTitle = "My Application";
        AppSubtitle = "Starting up...";
        AccentBrush = new SolidColorBrush(Color.FromRgb(0x5B, 0x8F, 0xF9));
    }

    protected override async Task LoadAsync(
        IProgress<SplashStatus> progress,
        CancellationToken cancellationToken)
    {
        progress.Report(new SplashStatus("Loading configuration...", 0.25));
        await Task.Delay(500, cancellationToken);

        progress.Report(new SplashStatus("Connecting to services...", 0.60));
        await Task.Delay(500, cancellationToken);

        progress.Report(new SplashStatus("Almost there...", 1.0));
        await Task.Delay(300, cancellationToken);
    }
}
```

Wire it up on the builder:

```csharp
var builder = FenestraApplication.CreateBuilder(args);
builder.UseMainWindow<MainWindow>();
builder.UseSplashScreen<MySplash>();
// ... other registrations ...
var app = builder.Build();
app.Run();
```

That's it. The splash appears immediately, displays progress while `LoadAsync` runs, closes itself, and your main window opens.

## LoadAsync and SplashStatus

`LoadAsync` is where your actual startup logic lives. It receives two parameters:

| Parameter | Description |
|---|---|
| `IProgress<SplashStatus> progress` | Channel for status updates. Calls to `Report` are marshaled to the UI thread and forwarded to both the splash card and the pipeline's observer. |
| `CancellationToken cancellationToken` | Signaled when the user clicks the close button or the app is shutting down. Honor it by passing it to async calls (`Task.Delay`, `HttpClient.SendAsync`, `DbContext.SaveChangesAsync`, ...). |

`SplashStatus` is a small readonly struct with two fields:

```csharp
public readonly struct SplashStatus
{
    public string Message { get; }   // human-readable text
    public double? Percent { get; }  // optional; [0, 1]; null = indeterminate

    public SplashStatus(string message, double? percent = null);
}
```

- When `Percent` is a value in `[0, 1]`, the progress bar becomes determinate.
- When `Percent` is `null`, the progress bar switches to indeterminate (marquee) mode. Use this when you don't know how long a step will take.

```csharp
// Determinate
progress.Report(new SplashStatus("Loading settings...", 0.2));

// Indeterminate
progress.Report(new SplashStatus("Waiting for server..."));
```

## Customization (Dependency Properties)

`SplashScreenBase` builds its default visual from a set of dependency properties. Set them in your derived constructor (or in XAML) -- no custom template is needed for the common case.

### Visual theme

| Property | Type | Default | Purpose |
|---|---|---|---|
| `CardBackground` | `Brush` | `#1F2430` | Fill of the rounded card. |
| `CardBorderBrush` | `Brush` | `#3A4256` | Stroke around the card. |
| `AccentBrush` | `Brush` | `#5B8FF9` | Progress bar fill and logo fallback ellipse. |
| `TitleForeground` | `Brush` | `White` | Title text color. |
| `SubtitleForeground` | `Brush` | `#98A1B3` | Subtitle text color. |
| `StatusForeground` | `Brush` | `#D7DCEA` | Status message text color. |
| `ProgressTrackBrush` | `Brush` | `#2B3142` | Unfilled portion of the progress bar. |
| `CardWidth` | `double` | `480` | Card (and window) width. |
| `CardHeight` | `double` | `260` | Card (and window) height. |

### Content

| Property | Type | Default | Purpose |
|---|---|---|---|
| `AppTitle` | `string` | `""` | Title rendered next to the logo. |
| `AppSubtitle` | `string` | `""` | Subtitle under the title. |
| `LogoSource` | `ImageSource?` | `null` | Logo shown in the header. When `null`, a placeholder ellipse filled with `AccentBrush` is used. |
| `BackgroundImageSource` | `ImageSource?` | `null` | Optional full-card background image (clipped to the rounded corners, `UniformToFill`). |
| `ShowCloseButton` | `bool` | `false` | When `true`, shows an "×" button in the top-right corner of the card that cancels loading. |

### Runtime state (bind from custom XAML)

These DPs are updated by the default `OnProgressChanged` handler. Bind to them from your own XAML to keep using the base progress wiring without writing any glue code.

| Property | Type | Purpose |
|---|---|---|
| `StatusMessage` | `string` | Latest status text reported by `LoadAsync`. |
| `ProgressValue` | `double` | Latest determinate progress value in `[0, 1]`. |
| `IsIndeterminate` | `bool` | `true` when the most recent report had `Percent == null`. |

Example of a themed splash with a logo loaded from a packed resource:

```csharp
public class BrandedSplash : SplashScreenBase
{
    public BrandedSplash()
    {
        AppTitle = "Contoso Suite";
        AppSubtitle = "Enterprise Edition";
        ShowCloseButton = true;

        CardBackground = new SolidColorBrush(Color.FromRgb(0x14, 0x1A, 0x2E));
        CardBorderBrush = new SolidColorBrush(Color.FromRgb(0x2E, 0x3A, 0x5C));
        AccentBrush = new SolidColorBrush(Color.FromRgb(0x7C, 0xC4, 0xFF));

        LogoSource = new BitmapImage(new Uri(
            "pack://application:,,,/Assets/logo.png", UriKind.Absolute));

        BackgroundImageSource = new BitmapImage(new Uri(
            "pack://application:,,,/Assets/splash-bg.jpg", UriKind.Absolute));
    }

    protected override Task LoadAsync(IProgress<SplashStatus> progress, CancellationToken ct)
        => Task.CompletedTask;
}
```

## Cancellation and the Close Button

Set `ShowCloseButton = true` to let the user abort startup. When clicked:

1. The `CancellationToken` passed to `LoadAsync` is signaled.
2. `LoadAsync` should observe the token and return as quickly as possible (pass it to every async call).
3. `SplashScreenBase` throws `OperationCanceledException` after the splash closes.
4. The Fenestra pipeline treats this as a user-requested abort and shuts the application down **without** opening the main window.

```csharp
protected override async Task LoadAsync(IProgress<SplashStatus> progress, CancellationToken ct)
{
    progress.Report(new SplashStatus("Connecting..."));
    await _httpClient.GetAsync("https://api.example.com/health", ct);
    // If ct is cancelled, GetAsync throws; the splash handles it cleanly.
}
```

Always pass `cancellationToken` to your async operations. A `LoadAsync` that ignores cancellation will keep running in the background even after the user closed the splash.

## Reporting Progress from Other Services

The splash's progress channel is registered in DI as `IProgress<SplashStatus>`, so any service constructed during startup can inject it and push updates to the same UI -- even if that service has no reference to the splash class.

```csharp
public class SettingsLoader
{
    private readonly IProgress<SplashStatus> _progress;

    public SettingsLoader(IProgress<SplashStatus> progress)
    {
        _progress = progress;
    }

    public async Task LoadAsync(CancellationToken ct)
    {
        _progress.Report(new SplashStatus("Loading settings...", 0.3));
        await Task.Delay(200, ct);
        // ...
    }
}
```

`IProgress<SplashStatus>` is registered in DI **only** when `UseSplashScreen<T>()` has been called. Services that should compile regardless of whether a splash is configured should accept an `IProgress<SplashStatus>?` (nullable) and null-check before reporting, or resolve it lazily from the service provider.

```csharp
public class SettingsLoaderOptional
{
    private readonly IProgress<SplashStatus>? _progress;

    public SettingsLoaderOptional(IProgress<SplashStatus>? progress = null)
    {
        _progress = progress;
    }

    public async Task LoadAsync(CancellationToken ct)
    {
        _progress?.Report(new SplashStatus("Loading settings...", 0.3));
        await Task.Delay(200, ct);
    }
}
```

## Observing Progress (Logging / Telemetry)

`WpfSplashCoordinator` exposes a `ProgressReported` event that fires on every status update, whether it came from the splash's own `LoadAsync` or from another service writing to `IProgress<SplashStatus>`. Subscribe to it for logging, telemetry, or tests.

```csharp
var coordinator = services.GetRequiredService<WpfSplashCoordinator>();
coordinator.ProgressReported += (_, status) =>
{
    _logger.LogInformation("Splash: {Message} ({Percent})", status.Message, status.Percent);
};
```

The event fires on whichever thread called `Report` -- typically the UI thread, because `SplashScreenBase` runs the progress pipeline through a `Progress<T>` that captures the dispatcher's synchronization context.

## Using Custom XAML

When the built-in card is not enough, you can declare your splash class with XAML. The derived class becomes a regular WPF `Window` whose content you control.

```xml
<services:SplashScreenBase
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:services="clr-namespace:Fenestra.Wpf.Services;assembly=Fenestra.Windows.Wpf"
    x:Class="MyApp.MySplash">

    <Grid Background="#0D1117" Width="600" Height="320">
        <StackPanel VerticalAlignment="Center" HorizontalAlignment="Center">
            <TextBlock Text="{Binding StatusMessage, RelativeSource={RelativeSource AncestorType=Window}}"
                       Foreground="White" FontSize="16" />
            <ProgressBar Value="{Binding ProgressValue, RelativeSource={RelativeSource AncestorType=Window}}"
                         IsIndeterminate="{Binding IsIndeterminate, RelativeSource={RelativeSource AncestorType=Window}}"
                         Minimum="0" Maximum="1" Height="6" Margin="0,12,0,0" />
        </StackPanel>
    </Grid>
</services:SplashScreenBase>
```

```csharp
public partial class MySplash : SplashScreenBase
{
    public MySplash()
    {
        InitializeComponent();
    }

    protected override async Task LoadAsync(IProgress<SplashStatus> progress, CancellationToken ct)
    {
        progress.Report(new SplashStatus("Loading..."));
        await Task.Delay(1000, ct);
    }
}
```

Two options for driving your custom UI:

1. **Bind to the base DPs** (`StatusMessage`, `ProgressValue`, `IsIndeterminate`) as shown above and let the default `OnProgressChanged` do the wiring.
2. **Override `OnProgressChanged`** and update your named XAML elements directly:

```csharp
protected override void OnProgressChanged(SplashStatus status)
{
    base.OnProgressChanged(status); // optional — keeps the DP state in sync
    MyCustomStatusBlock.Text = status.Message;
    MyCustomSpinner.IsActive = status.Percent is null;
}
```

The XAML root must be `services:SplashScreenBase` so your class remains an `ISplashScreen` the pipeline can drive.

## Full Example

A complete builder-style app with a themed splash that loads configuration, connects to a service, and supports user cancellation.

```csharp
using Fenestra.Core;
using Fenestra.Wpf;
using Fenestra.Wpf.Services;
using Microsoft.Extensions.DependencyInjection;
using System.Windows;
using System.Windows.Media;

// ── Splash ──────────────────────────────────────────────────────────────
public class StartupSplash : SplashScreenBase
{
    private readonly IConfigService _config;

    public StartupSplash(IConfigService config)
    {
        _config = config;

        AppTitle = "Fenestra Demo";
        AppSubtitle = "Loading your workspace";
        ShowCloseButton = true;

        CardBackground  = new SolidColorBrush(Color.FromRgb(0x14, 0x1A, 0x2E));
        CardBorderBrush = new SolidColorBrush(Color.FromRgb(0x2E, 0x3A, 0x5C));
        AccentBrush     = new SolidColorBrush(Color.FromRgb(0x7C, 0xC4, 0xFF));
    }

    protected override async Task LoadAsync(
        IProgress<SplashStatus> progress,
        CancellationToken cancellationToken)
    {
        progress.Report(new SplashStatus("Loading configuration...", 0.20));
        await _config.LoadAsync(cancellationToken);

        progress.Report(new SplashStatus("Connecting to services...", 0.55));
        await Task.Delay(800, cancellationToken);

        progress.Report(new SplashStatus("Preparing workspace...", 0.85));
        await Task.Delay(400, cancellationToken);

        progress.Report(new SplashStatus("Ready", 1.0));
    }
}

// ── Entry point ─────────────────────────────────────────────────────────
var builder = FenestraApplication.CreateBuilder(args);
builder.UseMainWindow<MainWindow>();
builder.UseErrorHandler();
builder.UseSplashScreen<StartupSplash>();
builder.Services.AddSingleton<IConfigService, ConfigService>();

var app = builder.Build();
app.Run();
```

## API Reference

### ISplashScreen

Contract for any splash screen the Fenestra pipeline can drive. Most apps derive from `SplashScreenBase` and never implement this directly.

| Member | Description |
|---|---|
| `Task RunAsync(IProgress<SplashStatus> progress, CancellationToken cancellationToken)` | Shows the splash, runs the loading logic, closes the splash. The returned task completes only after the splash has closed. |

### SplashScreenBase

Abstract `Window` base class. Derive from it and override `LoadAsync`.

| Member | Description |
|---|---|
| `LoadAsync(IProgress<SplashStatus>, CancellationToken)` | Abstract. Implement your startup logic here. Always honor the `CancellationToken`. |
| `OnProgressChanged(SplashStatus)` | Virtual. Default updates `StatusMessage`, `ProgressValue`, `IsIndeterminate`. Override to drive custom XAML. |

See the [Customization](#customization-dependency-properties) section above for the full list of dependency properties.

### SplashStatus

```csharp
public readonly struct SplashStatus
{
    public string Message { get; }
    public double? Percent { get; }  // null = indeterminate
    public SplashStatus(string message, double? percent = null);
}
```

### WpfFenestraBuilder.UseSplashScreen&lt;T&gt;

| Member | Description |
|---|---|
| `UseSplashScreen<TSplash>()` where `TSplash : class, ISplashScreen` | Registers the splash type as transient in DI and wires up the splash coordinator. Call before `Build()`. |

### WpfSplashCoordinator

Singleton registered whenever `UseSplashScreen<T>()` is called. Also registered in DI as `IProgress<SplashStatus>` so services can inject it directly.

| Member | Description |
|---|---|
| `event EventHandler<SplashStatus> ProgressReported` | Fires on every `Report` call. Use for logging, telemetry, or tests. |
| `void Report(SplashStatus)` | Explicit `IProgress<SplashStatus>` implementation. Raises `ProgressReported`. |

> **Note:** `IProgress<SplashStatus>` is registered in the DI container only when `UseSplashScreen<T>()` has been called. Services that optionally report splash progress should accept an `IProgress<SplashStatus>?` or wrap the DI lookup in a conditional resolve.
