# API Reference

Namespace: `MarcusMedina.ClassEnumerator`

## `EnumerateClasses<T>`

Generic static class. `T` is the interface or base class to search for.

### `GetClassesByInterface`

```csharp
IEnumerable<T> GetClassesByInterface(bool useCache = false, Assembly? assembly = null)
```

Returns instances of all non-abstract classes in the assembly that **implement** `T` (where `T` is an interface).

- Results are sorted by type name.
- Classes must have a public parameterless constructor.

### `GetClassesByInheritance`

```csharp
IEnumerable<T> GetClassesByInheritance(bool useCache = false, Assembly? assembly = null)
```

Returns instances of all non-abstract classes whose **direct base class** is `T`.

- Results are sorted by type name.
- Classes must have a public parameterless constructor.

### `GetTypesByInterface`

```csharp
IEnumerable<Type> GetTypesByInterface(bool useCache = false, Assembly? assembly = null)
```

Like `GetClassesByInterface` but returns `Type` objects instead of instances.
Useful when you need to inspect types without instantiating them.

### `GetTypesByInheritance`

```csharp
IEnumerable<Type> GetTypesByInheritance(bool useCache = false, Assembly? assembly = null)
```

Like `GetClassesByInheritance` but returns `Type` objects.

## Parameters

| Parameter | Default | Description |
|-----------|---------|-------------|
| `useCache` | `false` | Cache results per assembly — faster on repeated calls |
| `assembly` | `null` | Target assembly. Null = calling assembly |

## Performance

Without cache, reflection scans all types on every call. Enable `useCache: true` in hot paths or for plugins discovered at startup.
