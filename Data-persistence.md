The entry point of the local storage is to use the built-in tool provided by Apple: [CoreData](https://developer.apple.com/library/tvos/documentation/Cocoa/Conceptual/CoreData/index.html).

It provides a powerful system of storage, a user-friendly interface to declare model and automatic code generation.

Nevertheless, developers can expect another layer of abstraction in order to provide a fluent API and clear method calls to simplify daily work and delete boilerplate code.

#### Final choice: CoreStore

Various libraries exist to provide a nice solution to my previously mentioned problem :

* [ActiveRecord](https://github.com/kaneshin/ActiveRecord)
* [SwiftRecord](https://github.com/arkverse/SwiftRecord)
* [SuperRecord](https://github.com/michaelarmstrong/SuperRecord)
* [CoreStore](https://github.com/JohnEstropia/CoreStore)
* [SugarRecord](https://github.com/SwiftReactive/SugarRecord)

I've decided to use CoreStore since it has very complete features and its API is fluent as well (a single line produces a set of coherent operations).

After declaring the entities in the traditional way (i.e., using `.xcdatamodel` file and generating `NSManagedObject`), I can set up CoreStore.

First, I define a singleton class to manage the `DataStack` object from CoreStore. I simply use it in its default configuration. The code is the following:

```swift
import CoreStore

final class DataStoreManager: NSObject {
    
    // MARK: - Singleton set up
    
    static let sharedInstance = DataStoreManager();
    
    private override init() {
        super.init();
        
        // This prevents others from using the default '()' initializer for this class.
        
        self.synthesizeDataStoreManager();
    }
    
    // MARK: - CoreStore specific job
    
    private static let fileName: String = "POC.sqlite";
    
    let dataStack = DataStack();
    
    private func synthesizeDataStoreManager() {
        try! self.dataStack.addSQLiteStoreAndWait(fileName: DataStoreManager.fileName);
    }
}
```

Then, I edit the `QueryListRepos` class so that, after parsing the JSON data, we store it in the `DataStack` as follows:

```swift
DataStoreManager.sharedInstance.dataStack.beginSynchronous({ (transaction) -> Void in
    let deleted: Int = transaction.deleteAll(From(Repo))!;

    for repoDto: RepoDTO in repos {
        let repo: Repo = transaction.create(Into(Repo));
        repo.populateWithDto(repoDto);
    }
    
    transaction.commit();
});
```

And finally, I can retrieve these data from the database through the following call:

```swift
DataStoreManager.sharedInstance.dataStack.beginAsynchronous { (transaction) -> Void in
    let repos: Array<Repo> = transaction.fetchAll(From(Repo))!;
    // deal with data...
}
```