## Chain

```csharp
Chain.Empty<string>().Dump("shorter emptiness");

Chain.Null<int>().Dump("evil empty collection");

Chain.From(1, 2, 3).Dump("no curly braces");

Chain.Of("fools").Take(3).Dump();
```

## Paginated Result

```csharp
new PaginatedResults<int>(new[] { 10, 20, 30 }, 7, new Pagination(3, 1)).Dump("first page of three");

new PaginatedResults<int>(new[] { 40, 50, 60 }, 7, new Pagination(2, 2)).Dump("second page of four");
```

## Smart Enumerable

```csharp
new SmartEnumerable<string>(new[] { "x", "y", "z" })

/*
| Index | IsFirst | IsLast | Value |
|-------|---------|--------|-------|
| 0     | TRUE    | FALSE  | x     |
| 1     | FALSE   | FALSE  | y     |
| 2     | FALSE   | TRUE   | z     |
*/
```