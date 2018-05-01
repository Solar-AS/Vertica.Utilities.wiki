```csharp
bool condition = true;
Guard.Against(condition);

Guard.Against(true, "custom message");
Guard.Against(true, "custom '{0}'", "message");

Guard.Against<EvaluateException>(true, "custom '{0}'", "message");


string parameter = null;
Guard.AgainstNullArgument(nameof(parameter), parameter);

string anotherParameter = "";
//Guard.AgainstNullArgument(nameof(parameter), parameter);
//Guard.AgainstNullArgument(nameof(anotherParameter), anotherParameter);

Guard.AgainstNullArgument(new {parameter, anotherParameter});

Guard.AgainstArgument<DuplicateWaitObjectException>("a_parameter", "".IsEmpty());
```