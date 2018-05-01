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
```
## Mutable

```csharp
```
## Cancelable

```csharp
```
## Interfaces

```csharp
```

## Observations

```csharp
```

## Chaining

```csharp
```