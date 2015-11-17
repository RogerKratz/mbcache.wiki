# Introduction #

MbCache offers an interface, [IEventListener](https://github.com/RogerKratz/mbcache/blob/master/MbCache/Core/Events/IEventListener.cs), giving the user information when a cache item has been fetched, added or removed. Also, this interface's Warning method will be called when MbCache finds it appropiate.


## Details ##

The events fire **after** the respective action has happened. The events all contains a [EventInformation](https://github.com/RogerKratz/mbcache/blob/master/MbCache/Core/Events/EventInformation.cs) holding information of the generated cache key, the caching component's type, the method info and the argument values.

### Usage ###

To use this interface, pass in an implementation to the CacheBuilder like this
```
var cacheBuilder = new CacheBuilder(...);
cacheBuidler
  .For<MyCachingComponent>()
    .CacheMethod(c => c.MyMethod(null, null))
    .AsImplemented()
  .AddEventListener(new MyEventListener());
```

One obvious usage of the interface is getting statistics out of MbCache. A statistics event listener is bundled with MbCache, the [StatisticsEventListener](https://github.com/RogerKratz/mbcache/blob/master/MbCache/Core/Events/StatisticsEventListener.cs).

This interface could also be used if you want to log events. An example if log4net logging can be found [here](Logging).

Another example where this interface could be useful is if some cache entries should be invalidated when some other event occurs.