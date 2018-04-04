Some validations already created and ready for you composite and use to validate a model.

## NullValidation
It validates if an object can or can not accept null. Following the example below, you will learn how to use the null validation.

### Adding a validation that not accept null for the first name of a person.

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

Parameters passed:

```nameof(Person.FirstName)```: Group Name, in this case, the name of the property.

```x => x.FirstName```: member to be validated.

```"{0} can't be null"```: Message in case of fail. {0} will be replaced by the Group Name

```3```: Severity of the fail.

### Adding a validation that is valid when it is null
Adding using the shortcuts:
```csharp
 CompositeValidation<Person> validations = new CompositeValidation<Person>()
		    .Null(nameof(Person.LastName), x => x.LastName, "{0} can't be null", 3);
```

Traditional way:
´´´csharp
CompositeValidation<Person> validations = new CompositeValidation<Person>()
			.Add(new NullValidation(nameof(Person.FirstName), "{0} can't be null", true, 3), x => x.FirstName);
```


