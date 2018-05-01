## Age
```csharp
new Age(11.March(1977)).Dump("forty-ish");
new Age(7.November(2012), 14.November(2012)).Dump("one-week old");


DateTime terminus = 27.November(2012);
DateTime advent = terminus.AddYears(-300).AddDays(-15).AddHours(-3).AddMinutes(-30).AddSeconds(-15).AddMilliseconds(-3);
Age vampireAge = new Age(advent, terminus);
vampireAge.ToString().Dump("all components");
vampireAge.ToString(2).Dump("only two significant components");
vampireAge.ToString(7, includeTime: false).Dump("hours don't matter... blood does");


Age twoDays_2012 = new Age(27.November(2012), 29.November(2012)).Dump();
Age twoDays_1977 = new Age(11.March(1977), 13.March(1977)).Dump();

twoDays_1977.Equals(twoDays_2012).Dump("not quite the same");

(twoDays_1977 != twoDays_2012).Dump("operators agree");

twoDays_1977.CompareTo(twoDays_2012).Dump("comparison wise... they are");

(twoDays_2012 > vampireAge).Dump("2d !> 300y");
```

## Range

```csharp
/* CREATION */

var closed = new Range<int>(2, 4).Dump("Closed by default");

var factoryMade = Range.New("A", "Z").Dump("Leverages type inference");

var halfOpen = new Range<int>(2.Close(), 4.Open()).Dump("Half-open using bounds");

var halfClosed = Range.HalfClosed('a', 'z').Dump("Half-closed using shortcut");

Range.Degenerate(DateTime.UtcNow).Dump("A point becomes a degenerated range");

Range.Empty<TimeSpan>().Dump("Less than degenerated");

Range.CheckBounds("Z", "A").Dump("Check order before creation");

Range.AssertBounds(12m, 1m);

Range.New("Z", "A");



/* CONTAINMENT */

Range.Closed(2, 4).Contains(3).Dump("Well contained");

var halfOpen_2_4 = Range.HalfOpen(2, 4).Dump();

halfOpen_2_4.Contains(2).Dump("Lower is contained");

halfOpen_2_4.Contains(4).Dump("Upper is not");

Range.Empty<byte>().Contains(0).Dump("Empty contains nothing");



/* SET-LIKE */

Range.Closed(2, 4).Overlaps(Range.Closed(1, 3)).Dump("Clean overlapping");

Range.HalfOpen(2, 4).Overlaps(Range.HalfClosed(1, 2)).Dump("Bound overlapping");

Range.HalfOpen(2, 4).Overlaps(Range.HalfOpen(1, 2)).Dump("No overlapping if bounds not there");


Range.Open(2, 4).Intersect(Range.HalfOpen(-1, 3)).Dump("Range generation by intersection");

Range.Open(2, 4).Intersect(Range.Empty<int>()).Dump("Empty intersection is empty");


Range.Closed(2, 4).Join(Range.Closed(1, 3)).Dump("Join overlapping");

Range.HalfOpen(2, 4).Dump().Join(Range.HalfClosed(1, 2).Dump()).Dump("Join bound overlapping");

Range.Open(2, 4).Join(Range.Closed(7, 9)).Dump("Disjointed union");

Range.Empty<char>().Join(Range.Degenerate('a')).Dump("Empty is identity for .Join()");



/* LIMIT */

Range.Closed('a', 'z').Limit('m').Dump("Within Limits returns self");

Range.Closed("2", "4").Limit("1").Dump("Outside Limits returns lower");

Range.Open('2', '4').Limit('7').Dump("Outside Limits returns upper, regardless of containment");

Range.Open(2, 4).LimitLower(7).Dump("upper limits can obviated");

Range.Open(2, 4).LimitUpper(1).Dump("lower limits can obviated");

Range.Empty<double>().Limit(double.NegativeInfinity).Dump("Empty is very lenient");



/* GENERATION */

Range.Closed('a', 'z').Generate(c => Convert.ToChar(c + 1)).Dump("Generate elements inside range.");

Range.Open("0", "50").Generate(s => (byte.Parse(s) + 10).ToString()).Dump("Bounds nature is taken into account");

Range.Closed("koala", "koale").Generate(Range.StringGenerator).Dump("Strings have special generators, a-la Ruby");

Range.Open(0m, 10m).Generate(2).Dump("Addition operands can be inferred");

Range.Open("1", "10").Generate("1").Dump("Inference leads to surprises");



/* EQUALITY */

new Range<int>(2, 4).Equals(Range.Closed(2, 4)).Dump("Same bounds with same nature");

Range.New(2, 4).Equals(Range.Open(2, 4)).Dump("Same bounds with different nature");


new Hyperlinq("http://msdn.microsoft.com/en-us/library/vstudio/7h9bszxx%28v=vs.100%29.aspx").Dump("operator design guidelines");
new Hyperlinq("http://msdn.microsoft.com/en-us/library/vstudio/7h9bszxx%28v=vs.110%29.aspx").Dump("operator newer design guidelines");
(Range.Closed('a', 'z') == Range.Closed('a', 'z')).Dump("Equal is not the same");


Range.Closed<byte>(2, 4).Equals(Range.Closed<ulong>(2ul, 4ul)).Dump("Type matters");

Range.Empty<TimeSpan>().Equals(Range.Degenerate(TimeSpan.Zero)).Dump("Empty has brothers");

(Range.Empty<TimeSpan>() == Range.Empty<TimeSpan>()).Dump("Empty is unique");
```

## Option

```csharp
/* BUILDING */

Option<Exception> some = Option<Exception>.Some(new Exception("some exception")),
	none = Option<Exception>.None;

some = Option.Some(new Exception("inferred")).Dump();
none = Option.None(new Exception("default set at build time"));



/* CHECKING */

none.IsNone.Dump("I am no one!");

some.IsSome.Dump("I am someone");



/* VALUES */

some.Value.Dump("no exception");

none.Value.Dump("boom!");

none.ValueOrDefault.Dump("use build time default");

none.GetValueOrDefault(new Exception("default set at value time")).Dump("use value time default");



/* MAYBE */

Uri url = null;
Option<Uri> maybeClass = Option.Maybe(url);
maybeClass.Dump("null default");

maybeClass = Option.Maybe(url, () => new Uri("#", UriKind.Relative));
maybeClass.Dump("lazy loaded default");

url = new Uri("http://www.sun.com");
Option.Maybe(url).Dump("some class");


string s = null;
Option<string> maybeString = Option.Maybe(s);
maybeString.Dump("empty default");

maybeString = Option.Maybe(string.Empty);
maybeString.Dump("empty default");

Option.Maybe("not empty").Dump("some string");


int? nullable = null;
Option<int> maybeNullable = Option.Maybe(nullable);
maybeNullable.Dump("default default");

nullable = 365;
Option.Maybe(nullable).Dump("some number");


IEnumerable<int> collection = null;
Option<IEnumerable<int>> maybeEnumerable = Option.Maybe(collection);
maybeEnumerable.Dump("empty default");

collection = new int[0];
maybeEnumerable = Option.Maybe(collection);
maybeEnumerable.ValueOrDefault.Dump("empty default");

collection = new [] { 1, 2, 3 };
Option.Maybe(collection).Dump("some enumerable");
```

## Percentage
```csharp
new Percentage(60d).Dump("floating point 60%");

DecimalPercentage.FromFraction(.6m).Dump("fixed point 60%");

DecimalPercentage.FromAmounts(60L, 75L).Dump("80% from two amounts");
DecimalPercentage.FromAmounts(75L, 60L).Dump("125% from two amounts");

Percentage.FromDifference(20L, 10L).Dump("fifty percent bigger");
DecimalPercentage.FromDifference(10L, 20L).Dump("twice as small");

60m.Percent().Dump("fixed 60");
10d.AsPercentOf(100d).Dump("");


50m.Percent().Apply(100m).Dump("50% discount");


new Percentage(33.343d).ToString().Dump("default");
new DecimalPercentage(33.3m).ToString("{0:000.0000}").Dump("custom format");
var provider = new NumberFormatInfo { NumberDecimalSeparator = "¤", PercentSymbol = "ignored" };
new DecimalPercentage(33.3m).ToString("{0:000.0000}", provider).Dump("with a custom format provider");
```

## Chain of Responsibility

```csharp
void Main()
{
	// non-fluent chaining

	ChainOfResponsibilityLink<int> ten = new MoreThanTen(),
	five = new MoreThanFive();

	// chain base classes
	ten.Chain(five);
	// chain adapted interfaces to isolate chaining logic
	five.Chain(new ResponsibleLink<int>(new MoreThanThirty()));

	// invoke on a link? wat?
	ten.Handle(7);
	Util.RawHtml("<hr />").Dump();
	
	// none the wiser about handling
	ten.Handle(-1);
	Util.RawHtml("<hr />").Dump();
	
	// wiser about handling
	ten.TryHandle(12).Dump("Success");
	Util.RawHtml("<hr />").Dump();
	
	ten.TryHandle(2).Dump("Fail");
	Util.RawHtml("<hr />").Dump();


	// fluent chaining

	ChainOfResponsibilityLink<int> chain = ChainOfResponsibility
		.Empty<int>()
		// chain base classes
		.Chain(new MoreThanTen(), new MoreThanFive())
		// chain interfaces
		.Chain(new MoreThanThirty());

	chain.Handle(7);
	Util.RawHtml("<hr />").Dump();

	// none the wiser about handling
	chain.Handle(-1);
	Util.RawHtml("<hr />").Dump();
	
	// wiser about handling
	chain.TryHandle(12).Dump("Success");
	Util.RawHtml("<hr />").Dump();
	
	chain.TryHandle(2).Dump("Fail");
	Util.RawHtml("<hr />").Dump();
}

void split()
{

}

class MoreThanTen : ChainOfResponsibilityLink<int>
{
	public override bool CanHandle(int context)
	{
		return (context > 10).Dump(GetType().Name);
	}

	protected override void DoHandle(int context)
	{
		context.Dump(GetType().Name);
	}
}

class MoreThanFive : ChainOfResponsibilityLink<int>
{
	public override bool CanHandle(int context)
	{
		return (context > 5).Dump(GetType().Name);
	}

	protected override void DoHandle(int context)
	{
		context.Dump(GetType().Name);
	}
}

class MoreThanThirty : IChainOfResponsibilityLink<int>
{
	public bool CanHandle(int context)
	{
		return (context > 30).Dump(GetType().Name);
	}

	public void DoHandle(int context)
	{
		context.Dump(GetType().Name);
	}
}
```

## Enumerated

```csharp
void Main()
{
	#region hack #1: extension methods
	
	PlatformID platform = PlatformID.MacOSX;
	platform.IsMicrosoft().Dump("Forget polymorphism");
	
	#endregion
	
	#region hack #2: attributes
	
	RomanLiteral.D.NumericValue().Dump("Slow-er and no polymorphism");

	#endregion


	// but what if...
	Coin.Penny.DumpCoin();
	// Penny - 1 (Copper)
	Coin.Nickle.DumpCoin();
	// Nickle - 5 (Bronze)
	Coin.Dime.DumpCoin();
	// Dime - 10 (Silver)
	Coin.Quarter.DumpCoin();
	// Quarter - 25 (Silver)

	Coin.Values.Dump("≈ Enum.GetValues()", 1);

	Coin.Names.Dump("≈ Enum.GetNames()");
	
	Coin.Parse("Dime").DumpCoin("Enum.Parse()");
	
	Coin.TryParse("dime", out Coin parsed).Dump("Enum.TryParse()");
	
	Coin.Penny.Equals(Coin.Nickle).Dump("Equality by name");
}

public static class PlatformExtensions
{
	public static bool IsMicrosoft(this PlatformID platform)
	{
		return platform != PlatformID.MacOSX && platform != PlatformID.Unix;
	}
}

[AttributeUsage(AttributeTargets.Field)]
public class NumericValueAttribute : Attribute
{
	private readonly ushort _value;
	public NumericValueAttribute(ushort value)
	{
		_value = value;
	}

	public ushort Value { get { return _value; } }
}

public static class RomanLiteralExtensions
{
	public static ushort NumericValue(this RomanLiteral literal)
	{
		return Enumeration.GetAttribute<RomanLiteral, NumericValueAttribute>(literal).Value;
	}
}

public enum RomanLiteral
{
	[NumericValue(1)] I,
	[NumericValue(5)] V,
	[NumericValue(10)] X,
	[NumericValue(50)] L,
	[NumericValue(100)] C,
	[NumericValue(500)] D,
	[NumericValue(1000)] M
}


public interface ILightReflector
{
	Color Color { get; }
	string Describe();
}

public class Coin : Enumerated<Coin>, ILightReflector
{
	private readonly Color _color;
	private readonly string _colorDescription;
	private readonly byte _value;
	private Coin(string name, byte value, Color color, string colorDescription) : base(name)
	{
		_value = value;
		_color = color;
		_colorDescription = colorDescription;
	}

	public byte Value { get { return _value; } }

	public Color Color { get { return _color; } }
	public string Describe()
	{
		return _colorDescription;
	}

	public static readonly Coin Penny = new Coin("Penny", 1, Color.FromArgb(184, 115, 51), "Copper");
	public static readonly Coin Nickle = new Coin("Nickle", 5, Color.FromArgb(205, 127, 50), "Bronze");
	public static readonly Coin Dime = new Coin("Dime", 10, Color.Silver, "Silver");
	public static readonly Coin Quarter = new Coin("Quarter", 25, Color.Silver, "Silver");
}

static class Ext
{ 
	public static void DumpCoin(this Coin coin, string msg = null)
	{
		string hexColor ="#" + coin.Color.R.ToString("X2") + coin.Color.G.ToString("X2") + coin.Color.B.ToString("X2");
		new { Name = Util.WithStyle(coin.Name, "color: " + hexColor), coin.Value}.Dump(msg);
	}

	/*public static void DumpCoin(this Enumerated<Coin> coin)
	{
		coin.Dump();
	}*/
}
```

## Enumeration

```csharp
void Main()
{
	#region definition
	
	Util.RawHtml("<h2>Definition</h2>").Dump();
	
	PlatformID platform = PlatformID.MacOSX;
	platform.Dump("Defined");
	
	platform = (PlatformID)256;
	platform.Dump("Undefined, doh!");
	
	Enum.IsDefined(typeof(PlatformID), platform).Dump("Oh, OK, it is undefined. And boxed too");
	Enumeration.IsDefined(platform).Dump("shorter");
	
	Enumeration.IsDefined<PlatformID>("MacOSX").Dump("value defined");
	Enumeration.IsDefined<PlatformID>("Macosx", true).Dump("value defined");
	Enumeration.IsDefined<PlatformID>(256).Dump("value undefined");
	Enumeration.IsDefined<PlatformID>(5).Dump("numeric value defined");
	
	//Enumeration.AssertDefined<PlatformID>("macosx");
	
	#endregion
	
	
	#region values
	
	Util.RawHtml("<hr/><h2>Values</h2>").Dump();
	
	Enumeration.GetUnderlyingType<PlatformID>().Dump("That's my type");
	
	Enumeration.GetValues<PlatformID>().Dump("All values");
	
	Enumeration.Invert(PlatformID.Xbox).Dump("Consoles are NOT computers, dude!");
	
	byte small = Enumeration.GetValue<PlatformID, byte>(PlatformID.MacOSX).Dump("Numeric type conversions apply");
	//Enumeration.GetValue<PlatformID, byte>((PlatformID)256).Dump("Exception for undefined values");
	
	Enumeration.TryGetValue((PlatformID)256, out byte? maybe).Dump("Nope");
	maybe.Dump("No value for undefined");
	
	#endregion
	
	
	#region to enum
	
	Util.RawHtml("<hr/><h2>To Enum</h2>").Dump();
	
	Enumeration.Cast<PlatformID>(6).Dump();
	
	PlatformID? casted;
	Enumeration.TryCast(256, out casted).Dump("Cannot cast");
	casted.Dump("I told you I could not cast");
	
	//Enumeration.Cast<PlatformID>(256);
	
	Enumeration.Parse<PlatformID>("MacOSX").Dump("Case-sensitive");
	
	Enumeration.TryParse("6", out PlatformID? parsed).Dump("Parse values");
	parsed.Dump("Works with values too");
	
	#endregion
	
	
	#region reflection
	
	Util.RawHtml("<hr/><h2>Reflection</h2>").Dump();

	Enumeration.GetField(MyEnum.One).Dump("A field");
	
	Enumeration.HasAttribute<MyEnum, MonitoringDescriptionAttribute>(MyEnum.Three).Dump("Check attributes");
	
	Enumeration.GetAttribute<MyEnum, ObfuscationAttribute>(MyEnum.Three).Dump("Get attribute");
	
	#endregion
	
	
	#region flags
	
	Util.RawHtml("<hr/><h2>Flags</h2>").Dump();

	Enumeration.IsFlags<FlagEnum>().Dump("Check");
	// True

	FlagEnum.One
		.SetFlag(FlagEnum.Four).Dump("Set")
		.UnsetFlag(FlagEnum.One).Dump("Unset")
		.ToggleFlag(FlagEnum.One).Dump("Toggle on")
		.ToggleFlag(FlagEnum.One).Dump("Toggle off")
		.GetFlags().Dump("Include Zero");

	(FlagEnum.One | FlagEnum.Four).GetFlags(ignoreZeroValue: true).Dump("Do not include zero");

	#endregion
}

public enum MyEnum : byte
{
	One = 1,
	[ObfuscationAttribute]
	Three = 3
}

[Flags]
public enum FlagEnum : byte
{
	Zero = 0,
	One = 1,
	Four = 4
}
```

