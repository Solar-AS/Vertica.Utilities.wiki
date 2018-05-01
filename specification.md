## Objects
```csharp
void Main()
{
	ISpecification<int> oddness = new OddSpec();
	oddness.IsSatisfiedBy(11).Dump("eleven is pretty odd");
	
	oddness.IsSatisfiedBy(42).Dump("42? not so much");


	// negate
	ISpecification<int> evenness = oddness.Not();
	evenness.IsSatisfiedBy(42).Dump("but 42 makes a pretty good even number");

	
	// compose
	ISpecification<int> plentyOfOddness = new PlentySpec()
		.And(oddness);
	plentyOfOddness.IsSatisfiedBy(5).Dump("come on! five is not that plenty");
	plentyOfOddness.IsSatisfiedBy(7).Dump("seven, on the other hand...");
	
	var easyToPlease = oddness.Or(evenness);
	easyToPlease.IsSatisfiedBy(1).Dump("odds will do");
	easyToPlease.IsSatisfiedBy(2).Dump("and so will evens");

	// complex composition flows
	var crazy = oddness.Or(evenness.Not()).And(plentyOfOddness);
	crazy.IsSatisfiedBy(7).Dump("surely satisfied");
	crazy.IsSatisfiedBy(8).Dump("but of course not!");


	// clumsy to use with LINQ
	Enumerable.Range(0, 10)
	.Where(oddness.IsSatisfiedBy)
	.Dump("some odd numbers");
}

public class OddSpec : Specification<int>
{
	public override bool IsSatisfiedBy(int item)
	{
		return (item % 2) != 0;
	}
}

public class PlentySpec : Specification<int>
{
	public override bool IsSatisfiedBy(int item)
	{
		return item > 5;
	}
}
```

## Predicates
```csharp
void Main()
{
	// predicates as specs
	Predicate<int> oddness = i => (i % 2) != 0;
	oddness(11).Dump("eleven is pretty odd");
	
	oddness(42).Dump("42? not so much");
	
	// predicate composition does not flow
	Func<int, bool> evenness = i => !oddness(i);
	evenness(42).Dump("but 42 makes a pretty good even number");
	
	Predicate<int> easyToPlease = i => oddness(i) || evenness(i);
	easyToPlease(1).Dump("odds will do");
	
	easyToPlease(2).Dump("and so will evens");

	// with a little help from my names
	Predicate<int> plentyOfOddness = i => Numbers.Plenty(i) && oddness(i);
	plentyOfOddness(5).Dump("come on! five is not that plenty");
	
	plentyOfOddness(7).Dump("seven, on the other hand...");

	// complex composition gets crazier
	Func<int, bool> crazy = i => (oddness(i) || !evenness(i)) && plentyOfOddness(i);
	crazy(7).Dump("surely satisfied");
	
	crazy(8).Dump("but of course not!");
}

// naming helps
public static class Numbers
{
	public static readonly Predicate<int> Plenty = i => i > 5;
}
```

## Predicate Specification
```csharp
void Main()
{
	var isOdd = new OddSpec();
	
	// predicate specs ARE specs
	isOdd.IsSatisfiedBy(11).Dump("eleven is pretty odd");
	isOdd.Not().IsSatisfiedBy(42).Dump("but 42 makes a pretty good even number");
	new PlentySpec().And(isOdd).IsSatisfiedBy(5).Dump("come on! five is not that plenty");

	// better LINQ usage...
	Enumerable.Range(0, 10)
	.Where(isOdd)
	.Dump("some odd numbers");

	// ...via implicit magic
	Predicate<int> predicate = isOdd.Predicate;
	predicate = isOdd;

	Func<int, bool> func = isOdd.Function;
	func = isOdd;

	var huge = PredicateSpecification.For<int>(i => i > 10).Dump("in place creation");
	
	(huge && !isOdd).IsSatisfiedBy(16).Dump("HUGE and even via operators");	
}

public class OddSpec : PredicateSpecification<int>
{
	public OddSpec() : base(spec) { }
	private static bool spec(int item)
	{
		return (item % 2) != 0;
	}
}
public class PlentySpec : PredicateSpecification<int>
{
	public PlentySpec() : base(spec) { }
	private static bool spec(int item)
	{
		return item > 5;
	}
}
```

## Expression Specification
```csharp
void Main()
{
	var isOdd = new OddSpec();

	// expression specs ARE specs
	isOdd.IsSatisfiedBy(11).Dump("eleven is pretty odd");
	isOdd.Not().IsSatisfiedBy(42).Dump("but 42 makes a pretty good even number");
	new PlentySpec().And(isOdd).IsSatisfiedBy(5).Dump("come on! five is not that plenty");


	// equally LINQ friendly
	Enumerable.Range(0, 10)
	.Where(isOdd)
	.Dump("some odd numbers");


	var huge = ExpressionSpecification.For<int>(i => i > 10).Dump("in place", 2);
	(huge && !isOdd).IsSatisfiedBy(16).Dump("HUGE and even with operators");



	// beyond Linq-to-objects
	var skipOne = ExpressionSpecification.For<Entity>(e => e.Id >= 2);
	
	Enumerable.Range(1, 4)
		.Select(n => new Entity { Id = n })
		.Where(skipOne)
		.Dump();
	
	new MongoClient()
		.GetDatabase("test")
		.GetCollection<Entity>("test")
		.AsQueryable()
		.Where(skipOne)
		.Dump();
}

public class OddSpec : ExpressionSpecification<int>
{
	public OddSpec() : base(i => (i % 2) != 0) { }
}

public class PlentySpec : ExpressionSpecification<int>
{
	public PlentySpec() : base(i => i > 5) { }
}

public class Entity 
{
	public long Id { get; set; }
}
```