Some validations already created and ready for you composite and use to validate a model.

**Example:**

Adding using the shortcuts:
```csharp
CompositeValidation<Person> validations = new CompositeValidation<Person>()
   .NotNull(nameof(Person.FirstName), x => x.FirstName, "{0} can't be null", 3);
```

Traditional way:
```csharp
CompositeValidation<Person> validations = new CompositeValidation<Person>()
	.Add(new NullValidation(nameof(Person.FirstName), "{0} can't be null", false, 3), x => x.FirstName);
```

the example above shows how to add validation to the first name property that will raise a failure when it is null.

Parameters passed:

`nameof(Person.FirstName)`: Group name of the validation, in this case, the name of the property.

`"{0} can't be null"`: the message in case of error. the {0} will be replaced by the group name.

`3`: the severity in case of failure.