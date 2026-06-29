# MarcusMedina.ClassEnumerator

Discover and instantiate classes at runtime using reflection — by interface or by inheritance. Includes optional caching for performance.

```bash
dotnet add package MarcusMedina.Reflection.ClassEnumerator
```

## Pages
- [[Getting Started]]
- [[API Reference]]
- [[Migration from MMPClassEnumerator]]

## Quick Example

```csharp
using MarcusMedina.ClassEnumerator;

// Get all classes implementing IPlugin
var plugins = EnumerateClasses<IPlugin>.GetClassesByInterface();

foreach (var plugin in plugins)
    plugin.Run();
```

## Links
- [NuGet.org](https://www.nuget.org/packages/MarcusMedina.Reflection.ClassEnumerator/)
- [GitHub](https://github.com/MarcusMedinaPro/MarcusMedina.ClassEnumerator)
