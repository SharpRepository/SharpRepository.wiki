## .NET Core 2.1
### Running each test 250.000 times
----------------------------------------------------
Direct Creation: [new InMemoryRepository()]
   419,0705 ms total -- 0,001676282 avg ms per

Custom repo hardcoded: [UserRepository : InMemoryRepository<User,int>]
   426,1627 ms total -- 0,0017046508 avg ms per

From config file: [RepositoryFactory.GetInstance<User, int>()]
   102343,4275 ms total -- 0,40937371 avg ms per

From config obj: [RepositoryFactory.GetInstance<User, int>(config)]
   994,6524 ms total -- 0,0039786096 avg ms per

Custom repo config: [UserRepository : ConfigurationBasedRepository<User, int>]
   951,6363 ms total -- 0,0038065452 avg ms per

StructureMap w/ config: [container.GetInstance<IRepository<User, int>>()]
   1303,3376 ms total -- 0,0052133504 avg ms per