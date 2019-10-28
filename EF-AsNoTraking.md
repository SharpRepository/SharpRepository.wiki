Since version 2.1.1 Ef and EfCore repository can run [AsNoTracking](https://docs.microsoft.com/it-it/ef/core/querying/tracking) function in order to detach objects and improve performance.

```
var strat = new GenericFetchStrategy<Contact>()
                .AsNoTracking();

var firstContact = repository.Get("1", strat);
```