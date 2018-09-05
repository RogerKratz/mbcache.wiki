# Introduction #

You can create your own [event listener](IEventListener) for logging. 

Here's an example using log4net.

	public class MbCacheLog4NetListener : IEventListener
	{
		private const string putMessage = 
                   "Adding cache value {0} for {1} (key: {2})";
		private const string deleteMessage = 
                   "Removing cache entries for {0} (key starts with: {1})";
		private const string cacheHitLogMessage = 
                   "Cache hit for {0} (key: {1})";

		private static readonly ILog log = LogManager.GetLogger("MbCache");

		public void OnCacheHit(CachedItem cachedItem)
		{
			if (log.IsDebugEnabled)
			{
				log.DebugFormat(cacheHitLogMessage, 
                                     cachedItem.EventInformation.MethodName(),
                                     cachedItem.EventInformation.CacheKey);
			}
		}

		public void OnCacheRemoval(CachedItem cachedItem)
		{
			if (log.IsDebugEnabled)
			{
				log.DebugFormat(deleteMessage, 
                                     cachedItem.EventInformation.MethodName(), 
                                     cachedItem.EventInformation.CacheKey);
			}
		}

		public void OnCacheMiss(CachedItem cachedItem)
		{
			if (log.IsDebugEnabled)
			{
			       log.DebugFormat(putMessage, 
                                    cachedItem.CachedValue, 
                                    cachedItem.EventInformation.MethodName(),
                                    cachedItem.EventInformation.CacheKey);
			}
		}
	}