# Contents
* [1. Overview](#1-overview)
* [2. Documentation Conventions](#2-documentation-conventions)
* [3. Using JCache in your Applications](#3-using-jcache-in-your-applications)
  * [3.1 Accessing the JSR107 Caching Provider and Cache Manager](#31-accessing-the-jsr107-caching-provider-and-cache-manager)
    * [3.1.1 Using Annotations](#311-using-annotations)
  * [3.2 Using JCache Annotations](#32-using-jcache-annotations)


# 1. Overview
This page covers how to use the JCache functionality in Payara 4.1.152.1.  
JSR107 (JCache) is implemented in Payara by Hazelcast.

# 2. Documentation Conventions

# 3. Using JCache in your Applications
The following section will detail how to access and use JCache in your code.  

## 3.1 Accessing the JSR107 Caching Provider and Cache Manager
To create a Cache, you will need a _CachingProvider_ and _CacheManager_. The embedded Hazelcast member in Payara has a _CachingProvider_ and _CacheManager_ registered to JNDI, so you do not have to create your own. To access them, import the following classes and initialise two variables like so:

```Java
import javax.cache.spi.CachingProvider;
import javax.cache.CacheManager;
...
Context ctx = new InitialContext();
CachingProvider provider = (CachingProvider) ctx.lookup("payara/CachingProvider");
CacheManager manager = (CacheManager) ctx.lookup("payara/CacheManager");
```

### 3.1.1 Using Annotations
You can also use Java annotations to access and use the _CachingProvider_ and _CacheManager_ embedded in Payara. Inject them into your application with CDI (note, your war or jar must be an implicit or explicit bean archive i.e. contains a CDI Bean with a bean defining annotation, an EJB Session Bean or a beans.xml file):

```Java
import javax.cache.CacheManager;
import javax.cache.spi.CachingProvider;
import javax.inject.Inject;
...
@Inject 
CacheManager manager;
@Inject
CachingProvider provider;
```

## 3.2 Using JCache Annotations
Payara has the necessary interceptors implemented for allowing the full set of JCache annotations to be used.

The JCache annotations are as follows:

* @CachePut - Puts the specified key and value in the cache.
* @CacheRemove - Removes the specified key and value from the cache.
* @CacheResult - Retrieves the value associated with the specified key.
* @CacheRemoveAll - Removes all keys and values from the cache.
