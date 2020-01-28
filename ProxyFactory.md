# Introduction #

MbCache uses an underlying proxy framework to create proxy objects. Two implementations are included in this package, `MbCache.Logic.Proxy.ProxyFactory` and `MbCache.ProxyImpl.LinFu.LinFuProxyFactory`.


# Details #

If you eg want to use your own implementation, do
```
var builder = new CacheBuilder()
   .SetProxyFactory(new MyProxyFactory());
```

Note! In distributed nuget package only default 'ProxyFactory' is bundled.