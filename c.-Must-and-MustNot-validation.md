## Must example:
```csharp
const string failMessage = "were you born tomorrow ?";
static Func<DateTime, bool> rule = x => (x <= DateTime.Today);

CompositeValidation<Person> validations = new CompositeValidation<Person>()
 .Must(nameof(Person.BirthDate), p => p.BirthDate, rule, failMessage);
```

## Must not example:
```csharp
const string failMessage = "were you born tomorrow ?";
static Func<DateTime, bool> rule = x => (x > DateTime.Today);

CompositeValidation<Person> validations = new CompositeValidation<Person>()
 .MustNot(nameof(Person.BirthDate), p => p.BirthDate, rule, failMessage);
```