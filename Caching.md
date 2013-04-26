# Caching
## Overview

SharpRepository has two separate concepts that come into play when using caching: Providers and Stategies.  Caching Providers are the technology that is going to do that actual caching like Memcached, Redis or System.Runtime.Caching, while a Caching Strategy decides how and what to cache.  SharpRepository has multiple providers and strategies already built with the ability to add your own easily if needed.

## Caching Providers

The default Caching Provider is the InMemoryCachingProvider and it comes with the base SharpRepository package.  This uses the System.Runtime.Caching implementation and is great for simple single server caching needs. 

If you are in a multiple server environment or cloud hosting then you can take advantage of the other providers we offer that are available via NuGet as separate packages.  We currently offer a [Memcached provider](http://nuget.org/packages/SharpRepository.Caching.Memcached/) as well as a [http://nuget.org/packages/SharpRepository.Caching.Redis/](Redis provider).  The Memcached provider is compatible with Amazon's ElastiCache since it is protocol-compliant with Memcached.

## Caching Strategies

There are currently two caching strategies and they are both included in the default SharpRepository library: StandardCachingStrategy and TimeoutCachingStrategy.

### StandardCachingStrategy

The standard caching strategy uses a combination of Write-Through caching and Generational caching.  Write-Through caching basically says, when you write to the database, write to cache as well.  So this is done when you call Add, Update or Delete.  Generational caching is a conservative caching approach for query results (i.e. GetAll, Find and FindAll calls) that only keeps a query result in cache until the repository that it is on has a change to the database.  So when you Add, Update or Delete using the repository, the queries for that repository are no longer valid.  This is a simple conservative approach that can show tremendous benefit in an environment with more reads than writes (which is actually very common).  Here is some more information on [Write-Through and Generational Caching](http://www.fairwaytech.com/2012/09/write-through-and-generational-caching/).

### TimeoutCachingStrategy

The timeout caching strategy caches items for a predefined amount of time.  There is no fancy logic, just keep this in cache for X seconds no matter what.

## Usage

Each repository type has an optional constructor parameter that accepts an ICachingStrategy.  If none is provided, then caching is not used for that repository.  Here is some code that should give you a good idea of how to use it.

    // standard caching strategy with default InMemory provider used
    var repos = new Ef5Repository<Order>(new TestObjectEntities("connection string here"),
                                            new StandardCachingStrategy<Order>());

    // standard caching strategy using Memcached provider
    //  since we use the Enyim.Caching.Memcached library, this default constructor uses the default configuration file for memcached
    repos = new Ef5Repository<Order>(new TestObjectEntities("connection string here"),
                                            new StandardCachingStrategy<Order>(new MemcachedCachingProvider()));

    // define the connection parameters for Memcached here instead of in the  configuration file
    repos = new Ef5Repository<Order>(new TestObjectEntities("connection string here"),
                                        new StandardCachingStrategy<Order>(new MemcachedCachingProvider("192.168.0.1", 11211, "username", "password")));

    // you can also disable the write-through part of the generational part if needed
    repos = new Ef5Repository<Order>(new TestObjectEntities("connection string here"),
                                            new StandardCachingStrategy<Order>() { GenerationalCachingEnabled = false});

    // using the timeout strategy with a 5 minute timeout, defaults to InMemory provider
    repos = new Ef5Repository<Order>(new TestObjectEntities("connection string here"),
                                            new TimeoutCachingStrategy<Order>(300));

    // same but using Memcached instead
    repos = new Ef5Repository<Order>(new TestObjectEntities("connection string here"),
                                            new TimeoutCachingStrategy<Order>(300, new MemcachedCachingProvider()));
