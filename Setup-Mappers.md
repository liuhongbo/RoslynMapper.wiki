Set up the mapper and build it in your program startup.

```csharp
var mapper = RoslynMapper.MapEngine.DefaultInstance;
mapper.SetMapper<A, B>();
...
mapper.Build();
```

The setup will compile the mappers at the end which will take about 2 to 3 seconds for the first time compiling.

The default map engine instance is used for most senarios. The map engine host all the type maps and mappers. If you want to use multiple map engines in your application,

```csharp
var mapper = new RoslynMapper.MapEngine();
```

This will create a new map engine shares nothing with the default map engine.

For the same source type to destination type, if you want to sepcify two different map rules. You can create two mappers with different names. For example, Map type A to type B, in your application some time you want to igore member value1, sometime you dont want to igore it, so you can create two different mappers for type A to B map.

```csharp
mapper.SetMapper<A,B>("mapper1").Ignore(t2=>t2.Value1);
mapper.SetMapper<A,B>("mapper2");
```

Then you can use the name to specify which mapper you want to use for the current mapping.

```csharp
mapper.Map<A,B>("mapper1",a,b);
```

> Setup for dynamic map is not needed.