# Migration from MMPClassEnumerator

`MarcusMedina.Reflection.ClassEnumerator` replaces the old `MMPClassEnumerator` package.

## Step 1 — Swap package

```bash
dotnet remove package MMPClassEnumerator
dotnet add package MarcusMedina.Reflection.ClassEnumerator
```

## Step 2 — Update namespace

```csharp
// Before
using MarcusMedinaPro.ClassEnumerator;

// After
using MarcusMedina.ClassEnumerator;
```

The class name `EnumerateClasses<T>` and all methods are unchanged.

## Version history

| Package | Status |
|---------|--------|
| `MMPClassEnumerator` | Deprecated |
| `MarcusMedina.Reflection.ClassEnumerator` | **Active** |
