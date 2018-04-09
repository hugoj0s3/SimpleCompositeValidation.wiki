Must example:
```csharp
 CompositeValidation<Person> validations = new CompositeValidation<Person>()
  .Must(nameof(Person.BirthDate), p => p.BirthDate, date => date <= DateTime.Today, "were you born tomorrow ?");
```