By default, RoslynMapper use the member's name to match the members. For example,

```csharp
public class A
{
    public string Name { get; set; }
}
public class B
{
    public string Name;
}
```

The setup for the mapper does not need to specify how the members bind.

```csharp
mapper.SetMapper<A,B>();
```

RoslynMapper can map source type's readable properties, fields, methods (without parameters) to destination type's writable properties and fields.

However if you have two members that have different name but you want to bind them, for example,

```csharp
public class A
{
    public string Name { get; set; }
}
public class B
{
    public string OtherName;
}
```

You can use the Bind method to sepecify the custom member bind.

```csharp
mapper.SetMapper<A, B>().Bind(t1=>t1.Name, t2=>t2.OtherName);
```
