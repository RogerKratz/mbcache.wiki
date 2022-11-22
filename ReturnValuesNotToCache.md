# Introduction #

By default MbCache will cache any (successful) method result. You can however explicitly say that certain return values should not be cached.


# Details #

An example

```
var builder = new CacheBuilder()
  .For<MyComponent>()
  .CacheMethod(m => m.SomethingReturningAnInt(), returnValuesNotToCache: new[]{1, 17})
  .As<IMyComponent>();
```