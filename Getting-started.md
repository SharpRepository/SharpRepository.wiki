# Getting Started
## What is SharpRepository?

SharpRepository is a generic repository written in c# which includes support for various relational, document and object databases including Entity Framework, RavenDB, MongoDb and Db4o. SharpRepository includes Xml and InMemory repository implementations as well. SharpRepository offers built-in caching options for AppFabric, Memcached, Redis and standard System.Runtime.Caching. SharpRepository also supports Specifications, FetchStrategies, Batches and Traits.

## Why use SharpRepository?

The Repository pattern is a facade that abstracts away the technical concerns of your persistence implementation by offering a collection-like interface for managing domain objects.  

Following this pattern, SharpRepository is a persistent ignorant seam which sits between your application and data access layer. By offering the needed separation of concerns, SharpRepository offers the ability to unit test against mocks as opposed to integration testing against the database itself and SharpRepository provides numerous persistence implementations (EF, RavenDb, etc) which can be swapped based on project needs. 

## How do I use SharpRepository?

Start by defining your entity type, e.g. Order, which will be managed by the repository.

    public class Order    
    {
       public int OrderId { get; set; }
       public string Name { get; set; }
    }

Once you have your Order type, and a reference to SharpRepository, you can instantiate your generic repository of type Order. In the example here, we're using the InMemoryRepository implementation. 

    var repo = new InMemoryRepository<Order>();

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

Next you can query your repository to find an entity or multiple entities.

    // Find
    var find = repo.Find(x => x.Name == "Big sale");
    find.OrderId.ShouldEqual(expectedOrderId);

    // Add multiple new orders
    var newOrders = new List<Order> { 
        new Order { Name = "New Order 2" }, 
        new Order { Name = "New Order 3" }, 
        new Order { Name = "New Order 4" }
    };
    repo.Add(newOrders);

    // FindAll
    var orders = repo.FindAll(x => x.Name.StartsWith("New Order"));
    orders.Count().ShouldEqual(3);

    orders = repo.FindAll(x => x.OrderId < 3);
    orders.Count().ShouldEqual(2);

    // GetAll
    var allOrders = repo.GetAll();
    allOrders.Count().ShouldEqual(4);

SharpRepository includes additional sample usages and implementation details in the SharpRepository.Samples, SharpRepository.Tests.Integration and SharpRepository.Tests projects. 

## Configuration Options

For more information on creating your repository instance and the options that are available, check out this blog post: [http://www.fairwaytech.com/2013/02/sharprepository-configuration/](http://www.fairwaytech.com/2013/02/sharprepository-configuration/)

## Have Questions?

Please use the google group for SharpRepository:
* sharprepository@googlegroups.com
* https://groups.google.com/d/forum/sharprepository
