# Blazor with Tailwind CSS Hot Reload

This guide explains how to set up Tailwind CSS with Hot Reload in a Blazor project.

## Prerequisites

- .NET SDK
- Node.js and npm installed

## 1. Install Dependencies

Initialize `package.json` if you haven't already (`npm init -y`), then install Tailwind CSS and the CLI:

```bash
npm install -D tailwindcss @tailwindcss/cli
```

## 2. Configure Tailwind

Create `tailwind.config.js` (if using v3) or use the v4 CSS-first approach.
For v4, create `wwwroot/app.css` with:

```css
@import "tailwindcss";
```

## 3. Update Project File (.csproj)

Add the following to your `.csproj` file to handle build-time compilation and file watching:

```xml
<ItemGroup>
    <Watch Include="./wwwroot/app.css" />
</ItemGroup>

<Target Name="TailwindDebug" BeforeTargets="Compile" Condition="'$(Configuration)' == 'Debug'">
    <Exec Command="npx tailwindcss -i ./wwwroot/app.css -o ./wwwroot/styles.css" />
</Target>

<Target Name="TailwindRelease" BeforeTargets="Compile" Condition="'$(Configuration)' == 'Release'">
    <Exec EnvironmentVariables="NODE_ENV=production" Command="npx tailwindcss -i ./wwwroot/app.css -o ./wwwroot/styles.css --minify" />
</Target>
```

## 4. Add Hot Reload Service

Add the `TailwindHotReloadService.cs` class to your project root. This service watches for CSS changes and triggers a browser refresh.

*(See `TailwindHotReloadService.cs` in this repo for the full code)*

Make sure the watcher path in the service points to your CSS location:
```csharp
Watcher = new FileSystemWatcher("./", "*.css"); // OR specific path like Path.Combine(Directory.GetCurrentDirectory(), "wwwroot")
```

## 5. Register Service in Program.cs

Register the service in `Program.cs` within the debug block:

```csharp
// Register TimeProvider for dependency injection if not already present
builder.Services.AddSingleton(TimeProvider.System);

#if DEBUG
// Tailwind hot reload integration
builder.Services.AddHostedService<TailwindHotReloadService>();
#endif
```

## 6. Update App.razor

In your `Components/App.razor` (or `_Host.cshtml`), link to the **output** CSS file:

```html
<head>
    <!-- ... -->
    <link rel="stylesheet" href="@Assets["/styles.css"]" />
    <!-- ... -->
</head>
```

## Usage

Run your application normally:

```bash
dotnet watch
```

Changes to `app.css` or using Tailwind classes in `razor` files will now trigger a rebuild/hot reload.
