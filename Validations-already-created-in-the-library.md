# Validations already created in the library

Some validations already created and ready for you composite and use to validate a model.

## NullValidation
It validates if an object can or can not accept null. Following the example below, you will learn how to use the null validation.

### Creating and adding a composite validation that not accept null for the first name of a person.
Adding NullValidation that not accept null
```csharp
CompositeValidation<Person> compositeValidation = new CompositeValidation<Person>()
                .Add(new NullValidation(nameof(Person.FirstName), false, "First Name can't be null", 3), x => x.FirstName);
```
Adding using the shortcuts
```csharp
CompositeValidation<Person> compositeValidation = new CompositeValidation<Person>()
                .NotNull(nameof(Person.FirstName), x => x.FirstName, "First Name can't be null", 3);
```
Parameters:
```nameof(Person.FirstName)```: Group Name in this case name of the property.

```x => x.FirstName```: Property to be validated.

```"First Name can't be null"```: Message that will be displayed in case of fail.

```3```: Severity of the fail.
