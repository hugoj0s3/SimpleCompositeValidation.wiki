```csharp
// {0} will be replaced by nameof(Person.FirstName)
const string formatMessage = "{0} can not be null";

CompositeValidation<Person> validations = new CompositeValidation<Person>()
	.NotNull(nameof(Person.FirstName), p => p.FirstName, formatMessage);
```