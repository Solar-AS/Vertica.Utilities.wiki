## Nullability

```csharp
IEnumerable<int> @null = null;

//@null.Any().Dump("crash");

IEnumerable<int> maybeNull = null;
(maybeNull ?? Enumerable.Empty<int>()).Dump("clumsy syntax");

maybeNull = new[] { 1, 2, 4 };
(maybeNull ?? Enumerable.Empty<int>().Select(i => i * 2)).Dump("watch parenthesis");

@null?.Any().Dump("null propagating operator to prevent errors, but null list are still evil");
// no message, because not executed

@null.EmptyIfNull().Dump("empty");

new[] { 1, 2, 3 }.NullIfEmpty().Dump("not empty");

Enumerable.Empty<int>().NullIfEmpty().Dump("null collections are evil nonetheless");

var containsNulls = new[] { "1", "2", null, "4", string.Empty, null };
containsNulls.Dump("with nulls")
	.SkipNulls().Dump("withoutNulls");
```

## Counting

```csharp
new int[0].HasOne().Dump("1: no elements");
new[] { 1 }.HasOne().Dump("1: one element");
new[] { 1, 2 }.HasOne().Dump("1: two elements");
Enumerable.Empty<int>().NullIfEmpty().HasOne().Dump("1: nulls");

new int[0].HasAtLeast(2).Dump("2+: no elements");
new[] { 1 }.HasAtLeast(2).Dump("2+: one element");
new[] { 1, 2 }.HasAtLeast(2).Dump("2+: two elements");
new[] { 1, 2, 3 }.HasAtLeast(2).Dump("2+: three elements");
Enumerable.Empty<int>().NullIfEmpty().HasAtLeast(2).Dump("2+: nulls");
```

## Iteration

```csharp
var oneToThree = new[] { new Exception("1"), new Exception("2"), new Exception("3") };

oneToThree.ForEach(e => e.Data.Add(e.Message, int.Parse(e.Message)));
oneToThree.Dump("non-fluent iteration");

oneToThree.For((e, i) => e.Data[e.Message] = i);
oneToThree.Dump("action with index");

oneToThree.For((e, i) => e.Data.Clear(), new[] { 0, 2 });
oneToThree.Dump("targeted action");

oneToThree.ForEach(_ => { });
// just iterate

var fourToSix = new[] { new Exception("4"), new Exception("5"), new Exception("6") };
fourToSix.Select(e => { e.Data.Add(e.Message, int.Parse(e.Message)); return e; })
	.First().Dump("clumsy and verbose with { and return");

	
fourToSix = new[] { new Exception("4"), new Exception("5"), new Exception("6") };
fourToSix.Selecting(e => e.Data.Add(e.Message, int.Parse(e.Message)))
	.Dump("fluent iteration");

fourToSix.Selecting((e, i) => e.Data[e.Message] = i)
	.Dump("fluent action with index");

fourToSix.Selecting((e, i) => e.Data.Clear(), new[] { 0, 2 })
	.Dump("fluent targeted action");
```

## To Delimited

```csharp
var enumerable = new[] { 1, 2, 3, 4 };

enumerable.ToDelimitedString().Dump("spaced-comma separated");

enumerable.ToDelimitedString(",").Dump("comma separated");

enumerable.ToDelimitedString(i => i + string.Empty).Dump("silly string conversion");

enumerable.ToDelimitedString(" | ", i => i + i + string.Empty).Dump("transformated pipe separation");

enumerable.ToCsv().Dump("comma separated shortcut");
```

## Generation

```csharp
var oneToThree = Enumerable.Range(1, 3);

oneToThree
	.Take(5).Dump("three at most")
	.ToCircular()
	.Take(5)
	.Dump("way more than three... closer to ∞");

var oneToSeven = Enumerable.Range(1, 7);
oneToSeven.ToStepped(3).Dump("get one every three elements");

var fourToSix = Enumerable.Range(4, 3).Dump();
oneToThree.Merge<int>(fourToSix).Dump("merged pairs");

int[] odds = { 1, 3, 5, 7 }, evens = {2, 4, 6, 8 };
odds.Interlace(evens).Dump("one of each");

new[] { "The", "quick", "brown", "fox" }.Interlace(Chain.Of(" "))
	.Dump("shorter enumerable stops interlace");

var numbers = new[] { 5, 6, 7, 8 };
var words = new[] { "cinq", "six", "sept", "huit" };
numbers.Zip(words).Dump("zip tuples together");

oneToThree.Concat(new[] { 4, 5, 6 }).Dump("noisy in-place concatenation");
oneToThree.Append(4, 5, 6).Dump("succint in-place concatenation");

Enumerable.Range(1, 20).ToArray()
	.Shuffle().Dump("shuffled using framework randomizer")
	.ToArray()
	.Shuffle(3).Dump("take 3 from the shuffled lot");
```

## Batching

```csharp
var twentyItems = new[]
{
	1, 2, 3, 4, 5, 6, 7, 8, 9, 0,
	1, 2, 3, 4, 5, 6, 7, 8, 9, 0
};

twentyItems.InBatchesOf(10).Dump("full batches");
twentyItems.InBatchesOf(9).Dump("last batch is not full" );
twentyItems.InBatchesOf(21).Dump("one full batch");
```

## Ordering

```csharp
Point twoOne = new Point(2, 1), oneTwo = new Point(1, 2);

new[] { twoOne, oneTwo }.Min(a => a.X).Dump("only X is returned");

new[] { twoOne, oneTwo }.MinBy(a => a.X).Dump("[1, 2]");
new[] { twoOne, oneTwo }.MaxBy(a => a.Y).Dump("[1, 2]");

var inputOfAQuery = new[] { 1, 2 };
Func<int[], IEnumerable<Point>> query = _ => new[] { twoOne, oneTwo };
query(inputOfAQuery).SortBy(p => p.X, inputOfAQuery).Dump("results in the same order as requested");
```

### ToHashset
```csharp
new[] { 1, 2, 3, 4, 3 }.ToHashSet().Dump("simple");

new[] { new Point(1, 11), new Point(2, 22), new Point(3, 33) }.ToHashSet(p => p.Y).Dump("based on selection");

IEqualityComparer<int> absoluteComparer = Eq<int>
	.By((x, y) => Math.Abs(x) == Math.Abs(y), x => Hasher.Default(Math.Abs(x)));
new[] { 1, 2, -3, 4, 3 }.ToHashSet(absoluteComparer).Dump("using custom comparer");
```