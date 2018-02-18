Use type resolver to fully specify how to map source type object to destination object

For example,

```csharp
public class A
{
    public int Value { get; set; }            
}
        
public class B
{
    public int OtherValue { get; set; }
    public string OtherString { get; set; }
}
mapper.SetMapper<A, B>().Resolve((s, d) => { d.OtherValue = s.Value * 4; d.OtherString = string.Format("Value is: {0}", s.Value); })
```
