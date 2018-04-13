Adding a email validations
```csharp
const string formatMessage = "{0} email is not valid";
// {0} will be replaced by nameof(Person.FirstName)

private CompositeValidation<Person> validations = new CompositeValidation<Person>()
  .Email(nameof(Person.FirstName), p => p.FirstName, formatMessage);
```