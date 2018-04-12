const string formatMessage = "{0} can't be empty";
// {0} will be replaced by nameof(Person.FirstName)

private CompositeValidation<Person> validations = new CompositeValidation<Person>()
    .NotEmpty(nameof(Person.FirstName), p => p.FirstName, formatMessage);