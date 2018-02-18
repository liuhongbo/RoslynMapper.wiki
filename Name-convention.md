Roslyn Mapper uses some name name conventions for the API. Understand the name conventions will help you understand the API.

**T1 represents the source type, T2 represents the destination type.**
For example,

```csharp
IMapping<T1, T2> Resolve(Expression<func<T2, object>> t2, Action<T1, T2> resolver); 
```

The first parameter is a lambda expression to specify a destination type member. The second parameter is a action used as the resolver. The resolver takes source type object and destination type object as the action's parameters.

**A mapper is a component that can map a source type object to the destination type object.**
For example,

```csharp
IMapping<T1, T2> SetMapper<T1, T2>();
```

**Mapping is the process of converting the source type object to the destionation type object. It is used in the fluent interface name.**

For example,
```csharp
public interface IMapping<T1, T2>
public interface IMemberMapping<T1, T2>
```