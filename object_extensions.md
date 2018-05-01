## Safety

```csharp
string @null = null, notNull = "notNull";

//@null.Substring(0, 2).Dump();

/* reference types */
@null.Safe(s => s.Substring(0, 2)).Dump();
notNull.Safe(s => s.Substring(0, 2)).Dump();
notNull.Safe(s => s.Substring(0, 2), s => s.Length > 10).Dump();

/* value types */
@null.SafeValue(s => s.Length).Dump();
notNull.SafeValue(s => s.Length).Dump();
notNull.SafeValue(s => s.Length, s => s.Length > 10).Dump();

@null.SafeToString().Dump();
@null.SafeToString("NULL").Dump();
@notNull.SafeToString("NULL").Dump();


/* the way of the dinosaur? */
string subs = @null?.Substring(0, 2).Dump("aloha");
int? len = @null?.Length.Dump("aloha");
string toS = @null?.ToString().Dump("aloha");
```

## Conversions

```csharp
object boxed = 3;
boxed.Unbox<int>().Dump("possible conversion");

boxed.Unbox<DataRowVersion>().Dump("imposible conversion");

boxed.Unbox<byte>().Dump("safe conversion");
boxed = int.MaxValue;
boxed.Unbox<byte>().Dump("unsafe conversion");

"true".UnboxBool().Dump();
"1".UnboxBool().Dump();
3.UnboxBool().Dump();
't'.UnboxBool().Dump("chars");
"FALSE".UnboxBool().Dump("and strings");
```

## Default

```csharp
Exception ex = null;
(ex == default(Exception)).Dump("long");
ex.IsDefault().Dump("shorter");

ex.IsNotDefault().Dump("negate");

2.IsDefault().Dump("value types");

AcceptRejectRule.None.IsDefault().Dump("enumerations");

int? nullable = null;
nullable.IsDefault().Dump("nullables");

/* boxed */
object reference = ex;
reference.IsBoxedDefault().Dump("'boxed' reference");

reference = 4;
reference.IsBoxedDefault().Dump("boxed value");

reference = default(int?);
reference.IsBoxedDefault().Dump("boxed nullable");
```
