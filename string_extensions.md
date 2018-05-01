## Emptiness

```csharp
string @null = null;

"something".IsEmpty().Dump();
@null.IsEmpty().Dump();
string.Empty.IsEmpty().Dump();

@null.IsNotEmpty().Dump();
" ".IsNotEmpty().Dump("spaces are empty too");
string.Empty.IsNotEmpty().Dump();

string.Empty.NullIfEmpty().Dump();
"something".NullIfEmpty().Dump();
@null.EmptyIfNull().Dump("empty");
"something".EmptyIfNull().Dump();
```
## Stripping

```csharp
string quijote = "En un lugar de La Mancha...";

quijote.Strip('.', 'E').Dump();
quijote.Strip("...").Strip("E").Dump();
"<strong>Bold</strong> and <e>cursive</e>".StripHtmlTags().Dump();

quijote.Strip('x').Dump("same old, same old");
```

## Substringing

```csharp
string quijote = "En un lugar de La Mancha...", @null = null;

quijote.Substr().Left(2).Dump();
quijote.Substr().Left(40).Dump("beyond end");
@null.Substr().Left(0).Dump("null propagation");

quijote.Substr().Right(3).Dump();
quijote.Substr().Left(40).Dump("beyond beginning");
@null.Substr().Right(0).Dump("null propagation");


quijote.Substr().LeftFromFirst(" un").Dump();
quijote.Substr().LeftFromFirst("m").Dump("not found");
quijote.Substr().LeftFromFirst("e", StringComparison.OrdinalIgnoreCase).Dump("beginning");

quijote.Substr().LeftFromLast("e").Dump();
quijote.Substr().LeftFromLast("m").Dump("not found");


quijote.Substr().RightFromFirst(" UN", StringComparison.InvariantCultureIgnoreCase).Dump();
quijote.Substr().RightFromFirst("m").Dump("not found");
quijote.Substr().RightFromFirst("...").Dump("end");

quijote.Substr().RightFromLast("e").Dump();
quijote.Substr().RightFromLast("m").Dump("not found");
```

## Formatting

```csharp
"not so enticing with string {0}".FormatWith("interpolation").Dump();

string s = "interpolation";
$"not so enticing with string {s}".Dump();
```

## Decomposition

```csharp
"1234567890".Chunkify(3).Dump();
"1234567890".Chunkify(100).Dump("one big chunk");


"input".Separate(1, "-").Dump();
"input".Separate(2, " ").Dump();
"input".Separate(100, "#").Dump("no separator");
```

## IO

```csharp
MemoryStream streamified = "1234567890".IO()
	.GetMemoryStream();

streamified.IO()
	.GetString()
	.Dump();
```

## HTTP

```csharp
"/æ".Http().UrlEncode().Dump();
"%2f%c3%a6".Http().UrlDecode().Dump();

"<a href='#'>something</a>".Http().HtmlEncode().Dump();
"&amp;amp&amp;".Http().HtmlDecode().Dump();
```

## Parse

```csharp
"1".Parse<int>().Dump();
//"not_a_decimal".Parse<decimal>().Dump();
string.Empty.Parse<int?>().Dump();
((string)null).Parse<bool>().Dump();

DateTime? parsed = "11/03/77".Parse()
	.AsNullable(s => DateTime.ParseExact(s, @"dd/MM/yy", CultureInfo.InvariantCulture))
	.Dump();
```

## Compression

```csharp
string l = "not so long string";

string compressed = l.Compress().Dump("useless for short strings");
compressed.Decompress().Dump();


l = new string('a', 2000);
compressed = l.Compress().Dump("now we are talking");
compressed.Decompress().Length.Dump();
```
