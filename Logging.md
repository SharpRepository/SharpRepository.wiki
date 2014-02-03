# SharpRepository Logging
## How to log what is going on

* Download the [SharpRepository.Logging](https://www.nuget.org/packages/SharpRepository.Logging/) NuGet package
* Setup [Common.Logging](https://www.nuget.org/packages/Common.Logging/) to use the logging frame work you prefer
* Add the [RepositoryLogging] attribute to the entities you would like to log (or for EF [use a common base class to log all entities](http://fairwaytech.com/2013/09/using-a-common-base-class-across-entity-framework-database-first-entities/))
* Set the logging level to Debug in order to have SharpRepository info logged

## More Info

* [SharpRepository Hooks](http://fairwaytech.com/2014/01/getting-your-hooks-into-sharprepository/)