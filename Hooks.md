# SharpRepository Hooks
## Aspect Oriented Approach

As of version 1.4.6, SharpRepository provides hooks into the lifecycle for queries and CRUD methods via decorating the entity itself.  In order to create a custom attribute you will need to inherit from RepositoryActionBaseAttribute and override the specific methods that you need.

## More Information

Check out the following articles that provide more details.

* [Getting your hooks into SharpRepository](https://web.archive.org/web/20190827200603/https://blog.fairwaytech.com/2014/01/getting-your-hooks-into-sharprepository)
* [Simple auditing with SharpRepository](https://web.archive.org/web/20190827200603/https://blog.fairwaytech.com/2014/01/simple-auditing-as-a-cross-cutting-concern-with-sharprepository)
* [Soft delete as a cross-cutting conern](https://web.archive.org/web/20150317100239/http://fairwaytech.com/2014/01/soft-delete-as-a-cross-cutting-concern-with-sharprepository/)
