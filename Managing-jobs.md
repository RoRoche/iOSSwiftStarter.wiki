Here we have the requests to a remote API and its parsing working. We could want to add an abstraction layer to isolate these two specific jobs in a single class.

That's why I decided to use [SwiftTask](https://github.com/ReactKit/SwiftTask).

To demonstrate how to use it, I first created a specific class to perform the REST call and the parsing.
I called it `QueryListRepos` and made it extend `Task<Void, Array<Repo>, NSError>`.

Now the deal is to configure it in its `init` using the `InitClosure` type. 
The `init` method takes a `String` parameter corresponding to the `user` we are looking for.
In the `InitClosure`, we define the expected behavior as follows:

```swift
let initClosure: InitClosure = { progress, fulfill, reject, configure in
            
    let request = Alamofire.request(ApiService.ListRepos(user: user, sort: ApiService.ListReposSort.DESC))
        .responseJSON { response in
                
            if(response.result.error != nil) {
                reject(response.result.error!);
            } else {
                if let JSON = response.result.value {
                    // JSON parsing
                    let repos: Array<Repo> = Mapper<Repo>().mapArray(JSON)!;
                            
                    // finish with success
                    fulfill(repos);
                } else {
                    // finish with error
                    let error: NSError = NSError(domain: "JSON parsing", code: 0, userInfo: [:]);
                    reject(error);
                }
            }                    
    }
            
    debugPrint(request);
            
    // we plug the cancel method of the Task to the cancel method of the request
    configure.cancel = {
        request.cancel();
    }
};
```

Then we just have to call the `super.init` method in the following manner:

```swift
super.init(weakified: false, paused: false, initClosure: initClosure);
```

And here we are: everywhere from the project, we can start this HTTP request and JSON parsing simply by writing:

```swift
let task = QueryListRepos(user: "a given user")
```

Now we can set up the `success` and `failure` callbacks for this task. A valuable advantage is that we can configure these callbacks inside the `init` method of the task, and after starting it in the considered component.

* In the task `init` function:

```swift
class QueryListRepos: Task<Void, Array<Repo>, NSError> {
    init(user: String!) {
        let initClosure: InitClosure = { progress, fulfill, reject, configure in
            // ...
        };
        
        super.init(weakified: false, paused: false, initClosure: initClosure);
        
        self.success { (value: Array<Repo>) -> Void in
            print("[QueryListRepos:init] task success");
        }.failure { (error: NSError?, isCancelled: Bool) -> Void in
            print("[QueryListRepos:init] task failure");
        }
    }
}
```

* In the view controller:

```swift
let task = QueryListRepos(user: user);
task.success { (value: Array<Repo>) -> Void in
    print("[ViewController:listRepos] task success");
}.failure { (error: NSError?, isCancelled: Bool) -> Void in
    print("[ViewController:listRepos] task failure");
}
```

It provides the following output:

```
[QueryListRepos:init] task success
[ViewController:listRepos] task success
```

The conclusion is: we can handle success/failure at task level (for a generic purpose for example) and in the starter component (for specific jobs ; in a view controller for example).