Must example:
```csharp
CompositeValidation<Person> validations = new CompositeValidation<Person>()
		    .Must(nameof(Person.BirthDate), p => p.BirthDate, date => date < DateTime.Today.AddDays(1), "you were born tommorow ?");
```