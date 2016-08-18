# Persistence Service
Persistence Service is a generic service for storing data in Core Data. It does most of the heavy lifting when performing CRUD operations (create, read, update, delete).
Features include:
* Simple methods for one-line CRUD operations;
* Synchronous and asynchronous versions;
* Multiple contexts through hierarchical service instances;
* Customizable update propagation;
* Transforms.

## Persistence Service basics
* Persistence Service instances correspond to Managed Object Contexts and are hierarchical same way as Managed Object Contexts are. Root instance is backed by a context that is associated with a persistent store and child instances are backed by nexted contexts and may be used for main queue operations or worker contexts.

* All methods that manipulate records have 2 versions: synchronous and asynchronous. 
  * Asynchronous version takes a pair of callbacks (`success` and `failure`) and a queue that will be used to invoke the callbacks. 
  * Synchronous version has a word `Wait` in the method name to highlight the fact that it will block the current thread and wait until the method completes. It returns `YES` if the operation succeeds or `NO` if it fails. In case of failure an error may be returned to the autoreleasing `error` parameter. For an example, see [Creating records](https://github.com/avaneyev/ServiceEssentials/wiki/Persistence-Service#creating-records)

* *Transforms* are a way of preventing Managed Objects from travelling across different components of the application. Using Managed Objects across the application usually implies the complexity of managing object mutability, their belonging to different contexts and non-trivial concurrency model. An alternative to that is to use transient (and preferrably read-only) objects across the application, loading data from managed objects to transient objects and storing transient object as managed. Simply put, *Transforms* are a single point of conversion between managed and transient objects for operations like *create* or *read*.

* Persistence options enum value (`SEPersistenceServiceSaveOptions`) is taken by every method that modifies the data. There are 3 possible values:
  * `SEPersistenceServiceDontSave` leads to any changes to not be saved. The changes are kept in the context and may be persisted later (explicitly or as part of another operation) or reverted.
  * `SEPersistenceServiceSaveCurrentOnly` causes the changes to be saved in the context that backs the service, but does not propagate the changes further (to a a context it is nested in or to a persistent store).
  * `SEPersistenceServiceSaveAndPersist` causes the changes to be saved to the context that backs the service and then all the way to persistent store.

* Persistence service interface is defined in the `SEPersistenceService` protocol, the implementation is provided by the `SEPersistenceServiceImpl` class.

## Initialization
There are 2 ways to initialize a root persistence service.
First uses a *managed object model* object:
```objective-c
- (nonnull instancetype)initWithDataModel:(nonnull NSManagedObjectModel *)dataModel storePath:(nonnull NSString *)storePath;
```
Second uses a *managed object model name*:
```objective-c
- (nonnull instancetype)initWithDataModelName:(nonnull NSString *)dataModelName storePath:(nonnull NSString *)storePath;
```
The first is most useful when a model is created at runtime in memory, the second is for loading the managed object model files (`*.momd`).
Here's an example:
```objective-c
NSArray *paths = NSSearchPathForDirectoriesInDomains(NSDocumentDirectory, NSUserDomainMask, YES);
NSString *documentsDirectory = [paths objectAtIndex:0];
NSString *coreDataPath = [documentsDirectory stringByAppendingPathComponent:@"MyDataModel.sqlite"];
SEPersistenceServiceImpl *persistenceService = [[SEPersistenceServiceImpl alloc] initWithDataModelName:@"MyDataModel" storePath:coreDataPath];
```
**Note:** the persistent service initializes asynchronously to avoid blocking the calling thread. The initialization may be time consuming, since it may need to create or migrate the physical store. When the service is initialized and ready to be used, `isInitialized` flag is set to `YES`. Performing any operations on an uninitialized service causes an exception.

There are a couple of methods to create child service instances, first creates a service backed by a main queue context and second creates a service backed by a private queue:
```objective-c
- (nonnull id<SEPersistenceService>)createChildPersistenceServiceWithMainQueueConcurrency;
- (nonnull id<SEPersistenceService>)createChildPersistenceServiceWithPrivateQueueConcurrency;
```

If explicit nested Managed Object Contexts are needed, there are methods to create them as well:
```objective-c
- (nonnull NSManagedObjectContext *)createChildContextWithMainQueueConcurrency;
- (nonnull NSManagedObjectContext *)createChildContextWithPrivateQueueConcurrency;
```
**Note:** a child persistence service instance is considered initialized only when its parent is initialized.

## Creating Records
There are two ways to create records with Persistence Service: individually or by transforming objects.
* Creating an individual record requires an object class (which **must** be a subclass of `NSManagedObject`) and an initializer block which should assign initial values to the newly created object. The method accept two additional parameters: `obtainPermanentId` determines if permanent ID should be obtained when creating an object in case it is needed for future reference, otherwise a temporary ID will be assigned to the object until it is persisted; `saveOptions` define how the result of the operation is persisted (see [basics](https://github.com/avaneyev/ServiceEssentials/wiki/Persistence-Service#persistence-service-basics) for details).
**Note:** Initializer is invoked on the managed context queue.
  * Asynchronous:
  ```objective-c
  [_persistenceService createObjectOfType:[MyManagedObject class] obtainPermanentId:NO initializer:^(MyManagedObject * _Nonnull instance) {
    // Initializing the newly created instance, for example assign a couple of fields
    instance.field1 = @"Value 1";
    instance.field2 = 2;
  } saveOptions:SEPersistenceServiceSaveAndPersist success:^{
    // handling successful object creation
  } failure:^(NSError * _Nonnull error) {
    // handling failure
  } completionQueue:dispatch_get_global_queue(QOS_CLASS_BACKGROUND, 0)];
  ```
  * Synchronous:
  ```objective-c
  NSError *error = nil;
  BOOL result = [_persistenceService createAndWaitObjectOfType:[MyManagedObject class] obtainPermanentId:NO initializer:^(MyManagedObject * _Nonnull instance) {
    // Initializing the newly created instance, for example assign a couple of fields
    instance.field1 = @"Value 1";
    instance.field2 = 2;
  } saveOptions:SEPersistenceServiceSaveAndPersist error:&error];
  ```
  
* Creating records by transforming objects is an easy way to create any number of objects of the same type from other objects (usually non-managed). Transforms take in an array of objects to transform and an initializer block that takes in an individual original object and its managed counterpart that is being created. Initializer block is invoked once for each object in the array.
  * Asynchronous:
  ```objective-c
  NSArray *people = @[ @"Alice", @"Bob", @"Carl" ];
  [_persistenceService createObjectOfType:[Person class] byTransformingObjects:people withTransform:^(NSString * _Nonnull name, Person * _Nonnull instance) {
    // Initializing the newly created instance, for example assign a field.
    instance.name = name;
  } saveOptions:SEPersistenceServiceSaveAndPersist success:^{
    // handling successful object creation
  } failure:^(NSError * _Nonnull error) {
    // handling failure
  } completionQueue:dispatch_get_main_queue()];
  ```
  * Synchronous:
  ```objective-c
  NSError *error = nil;
  NSArray *tags = @[ @"AAA1111", @"BBB2222", @"CCC3333" ];
  BOOL result = [_persistenceService createAndWaitObjectOfType:[Vehicle class] byTransformingObjects:tags withTransform:^(NSString * _Nonnull tag, Vehicle * _Nonnull instance) {
    // Initializing the newly created instance, for example assign a field.
    instance.tag = tag;
  } saveOptions:SEPersistenceServiceSaveAndPersist error:&error];
  ```
  
## Fetching Records (Read-Only)
There are three ways to read the data provided by the Persistence Service: fetch-transform, fetch with manual processing, and fetch by IDs with manual processing.
**Warning:** Managed objects that are sent to processing blocks are mutable (as normal managed objects), but the service is going to make best effort to detect if objects were modified, and will raise an error in that case. Methods capble of fetching and updating records should be used if objects need to be modified. See [Updating Records](https://github.com/avaneyev/ServiceEssentials/wiki/Persistence-Service#updating-records-fetch-for-writing).
* *Fetch-transform* is the opposite of create transform. It allows fetching records and simultaneously transforming them to objects of a different kind so that they have no relation to the managed store and can be used across the application. Fetch-transform takes in an object class (which **must** be a subclass of `NSManagedObject`), optional fetch parameters, and a transform block which takes in an object of requested class and returns a transformed object. Transform is invoked for each fetched object on the managed context queue. The result of the operation is an array of transformed objects.
  * Asynchronous:
  ```objective-c
  // Create fetch parameters with a predicate
  NSPredicate *predicate = [NSPredicate predicateWithFormat:@"...", ];
  SEFetchParameters *parameters = [SEFetchParameters fetchParametersWithPredicate:predicate];
  // Suppose there is a managed object class Person (a subclass of NSManagedObject),
  // and for each person we need a FullName object (not managed, subclass of NSObject),
  // which consists of first name and last name.
  // This example shows that a transform can be to any kind of object, not just strings or numbers.
  [_persistenceService fetchTransformObjectsOfType:[Person class] fetchParameters:parameters transform:^id _Nonnull(Person * _Nonnull person) {
    return [[FullName alloc] initWithFirstName:person.firstName lastName:person.lastName];
  } success:^(NSArray<FullName *> * _Nonnull results) {
    // handle the results, they are transformed objects at this point
  } failure:^(NSError * _Nonnull error) {
    // handle an error
  } completionQueue:dispatch_get_global_queue(QOS_CLASS_UTILITY, 0)];
  ```

  * Synchronous:
  ```objective-c
  // Create fetch parameters
  SEFetchParameters *parameters = ...;
  NSError *error = nil;
  NSArray<FullName *> *results = [_persistenceService fetchAndWaitTransformObjectsOfType:[Person class] fetchParameters:parameters transform:^id _Nonnull(Person * _Nonnull person) {
    return [[FullName alloc] initWithFirstName:person.firstName lastName:person.lastName];
  } error:&error];
  ```
  
* Fetch with manual processing takes in an object class, an optional fetch parameters and a block for processing results, but, unlike fetch-transform, the block gets an array of managed object (all fetch results), and those results may be processed as needed.
  * Asynchronous:
  ```objective-c
  // For example, we need the earliest manufacture year of all cars satisfying a predicate
  NSPredicate *predicate = [NSPredicate predicateWithFormat:@"...", ];
  // Create parameters that include the predicate and sort by the year
  SEFetchParameters *parameters = [SEFetchParameters fetchParametersWithPredicate:predicate sort:@[ [NSSortDescriptor sortDescriptorWithKey:@"modelYear" ascending:YES];
  __block NSInteger earliestYear = MAX_INT;
  [_persistenceService fetchReadOnlyObjectsOfType:[Car class] fetchParameters:parameters fetchedObjectProcessor:^(NSArray<Car *> * _Nonnull cars) {
    Car *earliest = cars.firstObject;
    earliestYear = earliest ? earliest.modelYear : MAX_INT;
  } success:^() {
    // handle the success, there are no explicit results, only what was captured in fetch processor.
    NSLog(@"Earliest year a car was made: %li", (long)earliestYear);
  } failure:^(NSError * _Nonnull error) {
    // handle an error
  } completionQueue:dispatch_get_main_queue()];
  ```

  * Synchronous:
  ```objective-c
  // For example, need a total number of cars satisfying a predicate
  NSPredicate *predicate = [NSPredicate predicateWithFormat:@"...", ];
  SEFetchParameters *parameters = [SEFetchParameters fetchParametersWithPredicate:predicate];
  __block NSUInteger count = 0;
  NSError *error = nil;
  BOOL result = [_persistenceService fetchReadOnlyAndWaitObjectsOfType:[Car class] fetchParameters:parameters fetchedObjectProcessor:^(NSArray<Car *> * _Nonnull cars) {
    count = cars.count;
  } error:&error];
  ```
  
* Fetch by IDs is similar to other kinds of fetch, but instead of taking in an object class and fetch parameters it takes in a list of object IDs. 
  * Asynchronous:
  ```objective-c
  // Suppose there are two objects that need to be fetched:
  NSManagedObjectID *firstObject = ...;
  NSManagedObjectID *secondObject = ...;
  [_persistenceService fetchReadOnlyObjectsByIds:@[ firstObject, secondObject ] fetchedObjectProcessor:^(NSArray<NSManagedObject *> * _Nonnull objects) {
    // do what's needed with the objects.
  } success:^() {
    // handle the success, there are no explicit results, only what was captured in fetch processor.
  } failure:^(NSError * _Nonnull error) {
    // handle an error
  } completionQueue:dispatch_get_main_queue()];
  ```

  * Synchronous:
  ```objective-c
  NSManagedObjectID *firstObject = ...;
  NSManagedObjectID *secondObject = ...;
  NSError *error = nil;
  BOOL result = [_persistenceService fetchReadOnlyAndWaitObjectsByIds:@[ firstObject, secondObject ] fetchedObjectProcessor:^(NSArray<NSManagedObject *> * _Nonnull objects) {
    // do what's needed with the objects.
  } error:&error];
  ```

## Updating Records (Fetch for Writing)
Updating records is very similar to reading them. The difference is that there is no transform - only manual update is available - and preocessing blocks now have a return value that determines how the changes should be persisted. For available persistence options see [basics](https://github.com/avaneyev/ServiceEssentials/wiki/Persistence-Service#persistence-service-basics)

There are two ways to select records for updating - with a query and with a list of record IDs.
* Updating records with a query takes the same parameters as read-only fetch does - object class and optional query parameters.
  * Asynchronous:
  ```objective-c
  SEFetchParameters *parameters = [SEFetchParameters ...];
  [_persistenceService fetchObjectsOfType:[Car class] fetchParameters:parameters fetchedObjectProcessor:SEPersistenceServiceSaveOptions^(NSArray<Car *> * _Nonnull cars) {
    for (Car *car in cars) 
    {
      car.needsMaintenance = YES;
    }
    return SEPersistenceServiceSaveAndPersist;
  } success:^() {
    // handle the success, there are no explicit results, only what was captured in fetch processor.
  } failure:^(NSError * _Nonnull error) {
    // handle an error
  } completionQueue:dispatch_get_main_queue()];
  ```

  * Synchronous:
  ```objective-c
  SEFetchParameters *parameters = [SEFetchParameters ...];
  NSError *error = nil;
  BOOL result = [_persistenceService fetchAndWaitObjectsOfType:[Car class] fetchParameters:parameters fetchedObjectProcessor:^(NSArray<Car *> * _Nonnull cars) {
    // Perform the updates.
  } error:&error];
  ```

* Updating records with a list of record IDs is also similar to its fetch counterpart. It takes a list of IDs and a processing block.
  * Asynchronous:
  ```objective-c
  // For example, a particular car just underwent maintenance
  NSManagedObjectID *aCarId = ...;
  [_persistenceService fetchObjectsByIds:@[ aCarId ] fetchedObjectProcessor:^(NSArray<Car *> * _Nonnull cars) {
    cars.firstObject.needsMaintenance = NO;
    return SEPersistenceServiceSaveCurrentOnly;
  } success:^() {
    // handle the success, there are no explicit results, only what was captured in fetch processor.
  } failure:^(NSError * _Nonnull error) {
    // handle an error
  } completionQueue:dispatch_get_main_queue()];
  ```

  * Synchronous:
  ```objective-c
  NSManagedObjectID *firstObject = ...;
  NSManagedObjectID *secondObject = ...;
  NSError *error = nil;
  BOOL result = [_persistenceService fetchReadOnlyAndWaitObjectsByIds:@[ firstObject, secondObject ] fetchedObjectProcessor:^(NSArray<NSManagedObject *> * _Nonnull objects) {
    // make necessary updates
    return SEPersistenceServiceDontSave;
  } error:&error];
  ```

## Deleting Records
Deleting records can be done by query or by a list of IDs, same way as fetch absent processing blocks.
* By query:
  * Asynchronous:
  ```objective-c
  SEFetchParameters *parameters = [SEFetchParameters ...];
  [_persistenceService deleteObjectsOfType:[Person class] fetchParameters:parameters saveOptions:SEPersistenceServiceSaveAndPersist success:^() { ... } failure:^(NSError * _Nonnull error) { ... } completionQueue:dispatch_get_main_queue()]];
  ```
  
  * Synchronous:
  ```objective-c
  SEFetchParameters *parameters = [SEFetchParameters ...];
  NSError *error = nil;
  BOOL result = [_persistenceService deleteObjectsAndWaitOfType:[Person class] fetchParameters:nil saveOptions:SEPersistenceServiceSaveAndPersist error:&error];
  ```
  
* By list of object IDs:
  * Asynchronous:
  ```objective-c
  // Don't specify any of the callbacks or a queue. 
  // This is a "submit and forget" kind of request, where request is put on the queue and the execution returns immediately.
  NSManagedObjectID *objectId = ...;
  [_persistenceService deleteObjectsByIds:@[ objectId ] saveOptions:SEPersistenceServiceSaveAndPersist success:nil failure:nil completionQueue:nil];
  ```
  * Synchronous:
  ```objective-c
  NSError *error = nil;
  BOOL result = [_persistenceService deleteObjectsAndWaitByIds:@[ objectId ] saveOptions:SEPersistenceServiceSaveAndPersist error:&error];  
  ```

## Explicitly Committing or Reverting Changes
Each mutating operation specifies a way its changes should be persisted. That makes persistence very flexible and performant.
For example:
* Transactions consisting of a number of related operations are possible. Operations should be performed with no persistence, and explicitly committed in the end. If one of the operations fails, they can all be reverted.
* Worker instances can perform and persist changes locally and periodically submit them to persistent store.
* Critical operation results may me persisted all the way to a backing store. The operation will not succeed until the change makes it all the way to the store.

### Saving changes:
  * Asynchronous:
  
  ```objective-c
  [_persistenceService saveAllWithOptions:SEPersistenceServiceSaveAndPersist success:^{ ... } failure:^(NSError * _Nonnull error) { ... } completionQueue:dispatch_get_main_queue()];
  ```
  * Synchronous:
  
  ```objective-c
  NSError *error = nil;
  BOOL result = [_persistenceService saveAllAndWaitWithOptions:SEPersistenceServiceSaveAndPersist error:&error];  
  ```
  
### Reverting changes
  * Asynchronous:
  
  ```objective-c
  [_persistenceService rollbackWithCompletion:^{ ... } completionQueue:dispatch_get_main_queue()];
  ```
  * Synchronous:
  
  ```objective-c
  [_persistenceService rollbackAndWait];  
  ```