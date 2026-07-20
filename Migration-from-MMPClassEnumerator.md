# Migration from MMPClassEnumerator

`MarcusMedina.Reflection.ClassEnumerator` replaces the old `MMPClassEnumerator` package.

## Step 1 — Swap package

```bash
dotnet remove package MMPClassEnumerator
dotnet add package MarcusMedina.Reflection.ClassEnumerator
```

## Step 2 — Nothing to change in code

The namespace stayed `MarcusMedinaPro.ClassEnumerator` — only the NuGet package ID changed. The class name `EnumerateClasses<T>` and all methods are unchanged, so existing `using` statements and call sites keep working as-is.

```csharp
using MarcusMedinaPro.ClassEnumerator; // still correct
```

## Version history

| Package | Status |
|---------|--------|
| `MMPClassEnumerator` | Deprecated |
| `MarcusMedina.Reflection.ClassEnumerator` | **Active** |
