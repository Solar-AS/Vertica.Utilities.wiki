## Canonical Visitor
```csharp
void Main()
{
	Employee clerk = new Clerk().Dump(),
		director = new Director().Dump(),
		president = new President().Dump();

	var visitor = new VacationConfigurator();
	clerk.Accept(visitor);
	director.Accept(visitor);
	president.Accept(visitor);

	clerk.Dump();
	director.Dump();
	president.Dump();
}

public abstract class Employee
{
	public byte DaysOfVacation { get; set; }
	public abstract void Accept(IEmployeeVisitor visitor);
}

public class Clerk : Employee
{
	public Clerk()
	{
		DaysOfVacation = 14;
	}

	public override void Accept(IEmployeeVisitor visitor)
	{
		visitor.Visit(this);
	}
}

public class Director : Employee
{
	public Director()
	{
		DaysOfVacation = 16;
	}

	public override void Accept(IEmployeeVisitor visitor)
	{
		visitor.Visit(this);
	}
}

public class President : Employee
{
	public President()
	{
		DaysOfVacation = 21;
	}

	public override void Accept(IEmployeeVisitor visitor)
	{
		visitor.Visit(this);
	}
}

// method per-subclass
public interface IEmployeeVisitor
{
	void Visit(Clerk clerk);
	void Visit(Director director);
	void Visit(President president);
}

public class VacationConfigurator : IEmployeeVisitor
{
	public void Visit(Clerk clerk)
	{
		clerk.DaysOfVacation += 2;
	}

	public void Visit(Director director)
	{
		director.DaysOfVacation += 4;
	}

	public void Visit(President president)
	{
		president.DaysOfVacation += 20;
	}
}
```

## Delegated Visitor
```csharp
void Main()
{
	Employee clerk = new Clerk().Dump(),
		director = new Director().Dump(),
		president = new President().Dump();

	var visitor = new GenericVisitor<Employee>()
		.AddDelegate<President>(d => d.DaysOfVacation += 20)
		.AddDelegate<Director>(d => d.DaysOfVacation += 4)
		.AddDelegate<Clerk>(d => d.DaysOfVacation += 2);

	clerk.Accept(visitor);
	director.Accept(visitor);
	president.Accept(visitor);

	clerk.Dump();
	director.Dump();
	president.Dump();
}

public abstract class Employee
{
	public byte DaysOfVacation { get; set; }
	public abstract void Accept(IVisitor<Employee> visitor);
}

public class Clerk : Employee
{
	public Clerk()
	{
		DaysOfVacation = 14;
	}

	public override void Accept(IVisitor<Employee> visitor)
	{
		visitor.Visit(this);
	}
}

public class Director : Employee
{
	public Director()
	{
		DaysOfVacation = 16;
	}

	public override void Accept(IVisitor<Employee> visitor)
	{
		visitor.Visit(this);
	}
}

public class President : Employee
{
	public President()
	{
		DaysOfVacation = 21;
	}

	public override void Accept(IVisitor<Employee> visitor)
	{
		visitor.Visit(this);
	}
}
```