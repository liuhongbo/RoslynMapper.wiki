Use the member resolver to specify how to map the specific member of the destination type.

For example,

```csharp
public class A
{
    public int Value { get; set; }            
}
        
public class B
{
    public int OtherValue { get; set; }
}

mapper.SetMapper<A, B>().Resolve(t2 => t2.OtherValue, (s, d) => d.OtherValue = s.Value * 5);
```
