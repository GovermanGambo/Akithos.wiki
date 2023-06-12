Consumer applications of Akithos should be a console application.

# Creating an application

Akithos requires you to extend the `Application` class:
```csharp
// MyApp.cs

using Akithos;

public class MyApp : Application
{
...
```

This will require you to implement two methods: `Configure(ApplicationOptions options)` and `OnDrawGUI()`. The former lets you configure your application.

For example, let's set our window properties:
```csharp
// MyApp.cs

protected override void Configure(ApplicationOptions options)
{
    options.ConfigureWindow(windowOptions =>
    {
        windowOptions.Title = "My Super App";
        windowOptions.Width = 1920;
        windowOptions.Height = 1080;
    });
}
```

Next, we'll go into the `Program.cs` class and write the following:
```csharp
// Program.cs

using Akithos;

AppBuilder.Configure<Application>().Start();
```

This will tell Akithos to use our custom `Application` class as an entrypoint and start the application.

Now, we can go into the `OnDrawGUI` method that we've implemented in `MyApp.cs` and call ImGui commands:

```csharp
// MyApp.cs

protected override void OnDrawGUI()
{
    ImGui.ShowDemoWindow();
}
```

# Persisting ImGui state
Akithos lets you easily configure the file which ImGui should store its settings, using the `Configure` method:
```csharp
// MyApp.cs

protected override void Configure(ApplicationOptions options)
{
    options
        .ConfigureImGui(imGuiOptions =>
        {
            imGuiOptions.UseIniSettingsFile("imgui.ini");
        });
}
```