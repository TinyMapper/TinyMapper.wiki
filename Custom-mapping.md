`TinyMapper` supports [TypeConverter](https://msdn.microsoft.com/en-us/library/system.componentmodel.typeconverter(v=vs.110).aspx)

The sample shows how to map `SourceClass` to `TargetClass`:

```csharp
public class TargetClass
{
	public string FullName { get; set; }
}

public class SourceClass
{
	public string FirstName { get; set; }
	public string LastName { get; set; }
}
```
### 1 Create custom type converter

```csharp
public sealed class SourceClassConverter : TypeConverter
{
	public override bool CanConvertTo(ITypeDescriptorContext context, Type destinationType)
	{
		return destinationType == typeof(TargetClass);
	}

	public override object ConvertTo(ITypeDescriptorContext context, CultureInfo culture, object value, Type destinationType)
	{
		var concreteValue = (SourceClass)value;
		var result = new TargetClass
		{
			FullName = string.Format("{0} {1}", concreteValue.FirstName, concreteValue.LastName)
		};
		return result;
	}
}
```

Here's additional [sample](https://msdn.microsoft.com/en-us/library/ayybcxe5.aspx)

### 2 Register the type converter

Thru attribute

```csharp
[TypeConverter(typeof(SourceClassConverter))]
public class SourceClass
{
	public string FirstName { get; set; }
	public string LastName { get; set; }
}
```
or  code

```csharp
TypeDescriptor.AddAttributes(typeof(SourceClass), new TypeConverterAttribute(typeof(SourceClassConverter)));
```

### 3 The last

```csharp
TinyMapper.Bind<SourceClass, TargetClass>();
var source = new SourceClass
{
	FirstName = "John",
	LastName = "Doe"
};

var result = TinyMapper.Map<TargetClass>(source);
```