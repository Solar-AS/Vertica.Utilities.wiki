## Raising Events

```csharp
// define inheritor from EventArgs
public class EventDataArgs : EventArgs
{
	public string S { get; set; }
	public int I { get; set; }
}

// declare event of type EventHandler<>
public event EventHandler<EventDataArgs> TheEvent;

// define method that "fires" event according to pattern
protected virtual void OnTheEvent(string s, int i)
{
	var handler = TheEvent;
	if (handler != null)
	{
		var args = new EventDataArgs { S = s, I = i };
		handler(this, args);
	}
}

protected virtual void OnTheEvent_Modern(string s, int i)
{
	var args = new EventDataArgs { S = s, I = i };
	TheEvent?.Invoke(this, args);
}

// fire the event
void Main()
{
	OnTheEvent("asd", 42);
	// nothing happened because we were not listening
	
	// listen and you'll hear
	TheEvent += (sender, e) =>
	{
		sender.Dump();
		e.Dump();
	};
	OnTheEvent("asd", 42);
	
	TheEvent.Raise(this, new EventDataArgs { S = "qwe", I = 123});
}
```
## Values

```csharp
void Main()
{
	// Single-Value
	Single += callback;
	Single.Raise(this, new ValueEventArgs<decimal>(42m));

	// Multi-Value
	Multi += callback;
	
	// factory constructed
	var multi = Args.Value("foo", 42);
	Multi.Raise(this, multi);
}

event EventHandler<ValueEventArgs<decimal>> Single;
void callback(object sender, ValueEventArgs<decimal> e)
{
	callback(sender, e as EventArgs);
}
event EventHandler<MultiEventArgs<string, int>> Multi;
void callback(object sender, MultiEventArgs<string, int> e)
{
	callback(sender, e as EventArgs);
}

void callback(object sender, EventArgs e)
{
	new { sender, e }.Dump();
}
```
## Mutable

```csharp
void Main()
{
	Mutable += callback;
	Mutable.Raise(this, Args.Mutable(42m));
}

event EventHandler<MutableValueEventArgs<decimal>> Mutable;
void callback(object sender, MutableValueEventArgs<decimal> e)
{
	e.Value = decimal.MinusOne;
	callback(sender, e as EventArgs);
}

void callback(object sender, EventArgs e)
{
	new { sender, e }.Dump();
}
```
## Cancelable

```csharp
void Main()
{
	Cancelable += callback_1;
	Cancelable += callback_2;
	
	Cancelable.Raise(this, new CancelEventArgs());

	ValueCancelable += callback_3;
	ValueCancelable += callback_4;

	ValueCancelable.Raise(this, Args.Cancel(-1));
}

// Define other methods and classes here
event EventHandler<CancelEventArgs> Cancelable;
void callback_1(object sender, CancelEventArgs e)
{
	callback(sender, e as EventArgs);
	e.Cancel();
}

void callback_2(object sender, CancelEventArgs e)
{
	callback(sender, e as EventArgs);
}

event EventHandler<ValueCancelEventArgs<int>> ValueCancelable;
void callback_3(object sender, ValueCancelEventArgs<int> e)
{
	callback(sender, e as EventArgs);
	if (e.Value < 0) e.Cancel();
}

void callback_4(object sender, ValueCancelEventArgs<int> e)
{
	callback(sender, e as EventArgs);
}

void callback(object sender, EventArgs e)
{
	new { sender, e }.Dump();
}
```
## Interfaces

```csharp
var multi = Args.Value("foo", 42);
IValueEventArgs<string> asSingleValue = multi;

IMutableValueEventArgs<decimal> asMutable = Args.Mutable(0m);

ICancelEventArgs asCancelable = new CancelEventArgs();
IValueEventArgs<int> asValue = Args.Cancel(42);
```

## Observations

```csharp
void Main()
{
	var chatty = new Chatty();
	
	chatty.PropertyChanging += callback;
	chatty.PropertyChanged += callback;	
	
	chatty.Barebones = 42;
	
	chatty.Extended = "42";
	
	/*chatty.Cancelable = 'a';
	chatty.Dump();
	chatty.PropertyChanging += (object _, PropertyChangingEventArgs e) =>
	{
		var withValue = (PropertyValueChangingEventArgs<char>)e;
		if (!char.IsUpper(withValue.NewValue)) withValue.Cancel();
		callback(_, e);
	};
	chatty.Cancelable = 'b';
	chatty.Dump();*/
	
}

public class Chatty : INotifyPropertyChanging, INotifyPropertyChanged
{
	public event PropertyChangingEventHandler PropertyChanging;
	public event PropertyChangedEventHandler PropertyChanged;

	private int _barebones;
	public int Barebones
	{
		get { return _barebones; }
		set
		{
			this.Notify(PropertyChanging, i => i.Barebones);
			_barebones = value;
			this.Notify(PropertyChanged, i => i.Barebones);
		}
	}

	private string _extended;
	public string Extended
	{
		get { return _extended; }
		set
		{
			string old = _extended;
			this.Notify(PropertyChanging, i => i.Extended, old, value);
			_extended = value;
			this.Notify(PropertyChanged, i => i.Extended, old, value);
		}
	}

	private char _cancelable;
	public char Cancelable
	{
		get { return _cancelable; }
		set
		{
			char old = _cancelable;
			bool cancelled = this.Notify(PropertyChanging, i => i.Cancelable, old, value);
			if (!cancelled)
			{
				_cancelable = value;
				this.Notify(PropertyChanged, i => i.Cancelable, old, value);
			}
		}
	}
}

void callback(object sender, EventArgs e)
{
	new { sender, e }.Dump(2);
}
```

## Chaining

```csharp
void Main()
{
	var chained = new ChainedEventArgs();
	
	Chained += (_, e) => e.Dump("executed");
	
	Chained += (_, e) =>
	{
		e.Handled = true;
		e.Dump("handler");
	};
	
	Chained += (_, e) => e.Dump("not executed");
	
	
	Chained.Raise(this, chained).Dump("was the event handled?");


	/*Abortable += (_, e) => { e.Dump("first"); return e.Value = 1; };
	
	Abortable += (_, e) => { e.Dump("second"); return e.Value = 2; };
	
	Abortable += (_, e) => { e.Dump("third"); return e.Value = 3; };
	
	var abortable = new MutableValueEventArgs<int>();
	Abortable.RaiseUntil(this, abortable, v => v % 2 == 0).Dump("was the event handled?");*/
}

event ChainedEventHandler<ChainedEventArgs> Chained;
event ChainedEventHandler<MutableValueEventArgs<int>, int> Abortable;
```