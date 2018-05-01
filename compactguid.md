```csharp
typeof(CompactGuid).IsValueType.Dump("Is a value type");

var compact = CompactGuid.NewGuid().Dump("factory method");
compact.Guid.Dump("access backing GUIDs");
compact.Value.Dump("shorter and url friendly");

new CompactGuid(Guid.Empty).Dump("create from existing GUIDs");

//new CompactGuid("My name is Prince").Dump("throw up with non base64");

CompactGuid.Encode(Guid.Empty).Dump("shortcut to shorten a GUID");
CompactGuid.Encode(Guid.Empty.ToString()).Dump("shortcut to shorten a GUID representation");

CompactGuid.Decode("AAAAAAAAAAAAAAAAAAAAAA").Dump("shortcut to expand compact representation");
```