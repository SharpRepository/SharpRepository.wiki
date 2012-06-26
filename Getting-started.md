# Getting Started
## What is SharpRepository?

SharpRepository is a generic repository written in c# which includes support for various relational, document and object databases including Entity Framework, RavenDB, and Db4o. #Repository includes Xml and InMemory repository implementations as well. #Repository offers built-in caching options for AppFabric, Memcache and standard System.Runtime.Caching. #Repository also supports Specifications, FetchStrategies, Batches and Traits.

## Why use SharpRepository?

Let's keep things simple. The Repository pattern is a facade that abstracts away the technical concerns of your persistence implementation by offering a collection-like interface for managing domain objects.         
        
SharpRepository is a persistent ignorant seam which sits between your application and data access layer. SharpRepository provides the generic base but also numerous persistence implementations (EF, RavenDb, etc) which can be swapped based on project needs. By offering the needed separation of concerns, SharpRepository promotes the ability to unit test agains mocks as opposed to intergration testing against the database itself.

For more information on the Repository Pattern:

* http://domaindrivendesign.org/books/#DDD
* http://martinfowler.com/eaaCatalog/repository.html
* http://msdn.microsoft.com/en-us/library/ff649690.aspx

## How do I use SharpRepository?

Start by defining your entity type, e.g. Order, which will be managed by the repository.

    public class Order    
    {
       public int OrderId{ get; set; }
       public string Name { get; set; }
    }

Once you have your Order type, and a reference to SharpRepository, you can instantiate your generic repository of type Order. In the example here, we're using the InMemoryRepository implementation. 

    var repo = new InMemoryRepository<Order, int>();

The most basic repository operations are CRUD (create, read, update, delete). 

    // Create 
    var create = new Order { Name = "Big sale" };
    repo.Add(create);

    const int expectedOrderId = 1;
    create.OrderId.ShouldEqual(expectedOrderId);

    // Read 
    var read = repo.Get(expectedOrderId);
    read.Name.ShouldEqual(create.Name);
            
    // Update
    read.Name = "Really big sale";
    repo.Update(read);
            
    var update = repo.Get(expectedOrderId);
    update.OrderId.ShouldEqual(expectedOrderId);
    update.Name.ShouldEqual(read.Name);

    // Delete
    repo.Delete(update);
    var delete = repo.Get(expectedOrderId);
    delete.ShouldBeNull();  

SharpRepository includes additional sample usages and implementation details in the SharpRepository.Samples, SharpRepository.Tests.Integration and SharpRepository.Tests projects. 