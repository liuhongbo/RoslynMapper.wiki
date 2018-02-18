Nested members mapping is supported by default. For example,

```csharp
public class A
{
    public class Int1
    {
        public int i = 10;
    }
    public Int1 i1 = new Int1();
}
public class B
{
    public class Int1
    {
        public int i;
    }
    public Int1 i1 { get; set; }
}
```

Just use the default mapper setup,

```csharp
mapper.SetMapper<A, B>();
```

The mapper is able to map the nested members use the default name matching rule.