The sample shows how to map `Person` to `PersonDto`

```csharp
public sealed class Person
{
	public string Email { get; set; }
	public string FirstName { get; set; }
	public Guid Id { get; set; }
	public string LastName { get; set; }
}
```
and 

```csharp
public sealed class PersonDto
{
	public string Email { get; set; }
	public string FirstName { get; set; }
	public Guid Id { get; set; }
	public string LastName { get; set; }
}
```

First of all `Bind` `Person` type to `PersonDto` type and we don't want map `Email` property. So it has been ignored.

```csharp
TinyMapper.Bind<Person, PersonDto>(config =>
{
	config.Ignore(x => x.Email);
});
```

```cshar
var person = new Person
{
	Id = Guid.NewGuid(),
	FirstName = "John",
	LastName = "Doe",
	Email = "support@tinymapper.net",
};
```
Now `TinyMapper` knows how to map `Person` object to `PersonDto` object.  Finally, call 

```cshar
var personDto = TinyMapper.Map<PersonDto>(person);
```