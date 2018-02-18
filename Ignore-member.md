You can ignore a member mapping if you the mapping is not needed. For example,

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

Ignore the member **Name**

```csharp
mapper.SetMapper<A, B>().Ignore(t1=>t1.Name);
```

