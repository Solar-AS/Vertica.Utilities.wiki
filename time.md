```csharp
Time.Now.Dump("stop using it");
Time.UtcNow.Dump("use this instead");
Time.Offset.Dump("we are ahead in DK");

Time.Today.Dump("! beginning of the day");
Time.Tomorrow.Dump("! a better today");
Time.Yesterday.Dump("! a worse today");

Time.MidNight.Dump("midnight");
Time.Noon.Dump("lunch time!");
Time.BeginningOfDay.Dump("midnight");
Time.EndOfDay.Dump("almost midnight, but not really");


Time.FirstDayOfWeek().Dump("Current culture dependent");
Time.LastDayOfWeek().Dump("Current culture dependent");


Time.OneWeek.Dump("week");
Time.OneDay.Dump("day");
Time.OneHour.Dump("hour");
Time.OneMinute.Dump("minute");
Time.OneSecond.Dump("second");


Time.UnixTimestamp.Dump("Now");
Time.ToUnixTime(Time.Now).Dump("proper date");


Action longRunning = () => Thread.Sleep(500),
	shortRunning = () => { };

Time.Measure(longRunning).Dump("measure long running actions");
Time.Measure(shortRunning, 100000).Dump("measure short running actions");

Stopwatch watch = Stopwatch.StartNew();
Time.Measure(watch, longRunning);
watch.IsRunning.Dump("watch it! it stops the watch after finishing");
Time.Measure(watch, shortRunning, 100000);
watch.Dump("only last operation measured");
```
## Time Extensions
```csharp
1992.IsLeapYear().Dump("Olympics, so... yeah");
Time.UtcNow.Week().Dump("only Danes understand week numbers");


Time.Today.BeginningOfDay().Dump("early, very early");
Time.Today.BeginningOfWeek().Dump("I don't like Mondays");
Time.Today.BeginningOfMonth().Dump("Payday... almost");
Time.Today.BeginningOfYear().Dump("Still hang-overed");
Time.Today.BeginningOf(Period.Month).Dump("period as argument");


Time.Today.EndOfWeek().Dump("slow Sunday");
Time.Today.EndOfMonth().Dump("running dry of cash");
Time.Today.EndOfYear().Dump("getting party started");


Time.Today.Difference(Time.Tomorrow).Dump("1 day-ish");
Time.Today.DiffersFrom(Time.Tomorrow).In(TimeSpan.FromDays(1)).Dump("a day is a day");
Time.Today.DiffersFrom(Time.Tomorrow).InLessThan(TimeSpan.FromHours(1)).Dump("1 d > 1 h");
Time.Today.DiffersFrom(Time.Tomorrow).InMoreThan(TimeSpan.FromHours(1)).Dump("1 d > 1 h");
Time.Today.DiffersFrom(Time.Tomorrow).InAtLeast(TimeSpan.FromHours(1)).Dump("1 d >= 1 h");
Time.Today.DiffersFrom(Time.Tomorrow).InAtMost(TimeSpan.FromHours(1)).Dump("1 d >= 1 h");
Time.Today.DiffersFrom(Time.Tomorrow).InNothing().Dump("today is not tomorrow");
Time.Today.DiffersFrom(Time.Tomorrow).InSomething().Dump("today is not tomorrow");


TimeSpan.FromDays(2).Ago().Dump("now - 2d");
TimeSpan.FromDays(2).FromNow().Dump("now + 2d");


TimeSpan.FromSeconds(59).Describe().Dump("seconds");
TimeSpan.Parse("00:01:01").Describe().Dump("lower bound minutes");
TimeSpan.Parse("00:03:31").Describe().Dump("upper bound minutes");
TimeSpan.Parse("03:03:31").Describe().Dump("lower bound hours");

TimeSpan.Parse("2.00:01:01").AsLapseDescription().Dump("referenced period");

new Hyperlinq("http://humanizr.net/").Dump("this is better");
```

## Time Testing
```csharp
Time.SetNow(new DateTimeOffset(1977, 3, 11, 3, 15, 0, TimeSpan.FromHours(1)));
Time.Now.Dump("born again");
Time.UtcNow.Dump("UTC too");

Time.ResetNow();
Time.Now.Dump("back to \"normal\"");
Time.UtcNow.Dump("back to \"normal\"");


using (TimeReseter.Set(new DateTimeOffset(1977, 3, 11, 3, 15, 0, TimeSpan.FromHours(1))))
{
	Time.Now.Dump("born again");
	Time.UtcNow.Dump("UTC too");
}
Time.Now.Dump("back to \"normal\"");
Time.UtcNow.Dump("back to \"normal\"");
```

