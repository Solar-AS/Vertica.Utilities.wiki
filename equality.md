## Eq
```csharp
void Main()
{
	// instead of declaring classes, we can the Eq factory
	
	// create an equalizer by property
	ChainableEqualizer<Subject> byProperties = Eq<Subject>.By(s => s.D);
	
	byProperties.Equals(Subject.b, Subject.d).Dump("same D");
	
	byProperties
		.Then(s => s.I)
		.Equals(Subject.b, Subject.d).Dump("different I");

	// use a full-blown delegate for customization
	var byDelegate = Eq<Subject>.By(
		(x, y) => StringComparer.Ordinal.Equals(x.S, y.S),
		s => StringComparer.Ordinal.GetHashCode(s.S));

	// IHasher
	Hasher.Zero(1).Dump("always zero");
	Hasher.Default(new Exception()).Dump("whatever .GetHashCode() returns");
}

public class MyEqualizer : ChainableEqualizer<Subject>
{
	protected override bool DoEquals(Subject x, Subject y)
	{
		// implement equality based on members of Subject
		return false;
	}

	protected override int DoGetHashCode(Subject x)
	{
		// generate a hash code on members of Subject
		return 0;
	}
}

public class Subject
{
	public string S { get; set; }
	public int I { get; set; }
	public decimal D { get; set; }

	public static Subject a = new Subject { S = "A", I = 4, D = 7.61m };
	public static Subject b = new Subject { S = "b", I = 1, D = 3.00m };
	public static Subject c = new Subject { S = "C", I = 3, D = 7.60m };
	public static Subject d = new Subject { S = "D", I = 2, D = 3.00m };
	public static Subject e = new Subject { S = "E", I = 5, D = 6.40m };

	public static List<Subject> All = new List<Subject> { e, d, b, a, c };
}
```
## Cmp
```csharp
void Main()
{
	Subject.All.Sort(Cmp<Subject>.By(p => p.I));
	Subject.All.Dump("sorted by I");
	
	Subject.All.Sort(Cmp<Subject>.By(p => p.I, Direction.Descending));
	Subject.All.Dump("sorted by I descending");

	// chaining comparers by direction
	Subject.All
		.OrderBy(s => s,
			Cmp<Subject>
				.By(p => p.D)
				.Then(p => p.S, Direction.Descending))
		.Dump("order by properties D and reverse S");

	// use the Comparison delegate
	var adaptComparison = Cmp<Subject>.By(
		(x, y) => StringComparer.Ordinal.Compare(x.S, y.S)) as ComparisonComparer<Subject>;
	Subject.All.Sort(adaptComparison);
	Subject.All.Dump("using a comparison on S");

	// adapt comparer from operators
	var adaptFromOperators = Cmp<Subject>.FromOperators() as OperatorComparer<Subject>;
	Subject.All.Sort(adaptFromOperators);
	Subject.All.Dump("using operators on D");

}

public class MyComparer : ChainableComparer<Subject>
{
	public MyComparer(Direction sortDirection = Direction.Ascending) : base(sortDirection) { }

	protected override int DoCompare(Subject x, Subject y)
	{
		// custom comparison of Subject
		return 0;
	}
}

public class Subject
{
	public string S { get; set; }
	public int I { get; set; }
	public decimal D { get; set; }

	public static Subject a = new Subject { S = "A", I = 4, D = 7.61m };
	public static Subject b = new Subject { S = "b", I = 1, D = 3.00m };
	public static Subject c = new Subject { S = "C", I = 3, D = 7.60m };
	public static Subject d = new Subject { S = "D", I = 2, D = 3.00m };
	public static Subject e = new Subject { S = "E", I = 5, D = 6.40m };

	public static List<Subject> All = new List<Subject> { e, d, b, a, c };

	public static bool operator >(Subject x, Subject y)
	{
		return x.D > y.D;
	}

	public static bool operator <(Subject x, Subject y)
	{
		return x.D < y.D;
	}
}
```