Must example:
```csharp
const string message = "were you born tomorrow ?";
static Func<DateTime, bool> rule = date => date <= DateTime.Today;

CompositeValidation<Person> validations = new CompositeValidation<Person>()
  .Must(nameof(Person.BirthDate), p => p.BirthDate, rule, message);
```