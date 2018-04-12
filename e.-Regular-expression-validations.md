Adding a Regular expression validations. In this example below it will validate the person's phone numbers according with pattern passed.
```csharp
const string formatMessage = "{0} contains letters or special characters";
const string onlyNumbersPattern = @"^[0-9]*$";
// {0} will be replaced by nameof(Person.Phone)

CompositeValidation<Person> validations = new CompositeValidation<Person>()
  .RegEx(nameof(Person.Phone), p => p.Phone, onlyNumbersPattern, formatMessage);
```