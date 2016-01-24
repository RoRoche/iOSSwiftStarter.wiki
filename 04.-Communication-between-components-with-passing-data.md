A typical example of a generic purpose that could be achieved in success/failure callbacks at task level is to fire a `NSNotification` to notify other components that the task is complete.

The `NSNotification` concept in iOS is interesting by itself. Through the `NSNotificationCenter`, it becomes possible to communicate between various components in a same application, and transmit data to observer(s).

Personally, I have been using it for many years now. Nevertheless, I'd like to have a more fluent syntax to set up my notifications and their observer(s). To solve this point, I found the following library: [Kugel](https://github.com/TakeScoop/Kugel).

![Kugel logo](https://camo.githubusercontent.com/39e379c16678549a49c611f1ad6304109bf25af6/68747470733a2f2f7777772e64726f70626f782e636f6d2f732f3237666a6733766a756764333066772f6b7567656c5f6c6f676f2e706e673f7261773d31)

Just what I need: 

* a wrapper to easily publish a notification, 
* to subscribe to one or more notifications at the same time 
* and unsubscribe from all notifications in one line.

Simple, effective.

So I've just defined an abstract class to encapsulate a common job for a termination query event.

Here is the code:

```swift
public class AbstractQueryNotification {
    
    private struct UserInfo {
        static let Results: String = "results";
        static let Error: String = "error";
        static let IsCancelled: String = "isCancelled";
    }
    
    public class func buildUserInfoSuccess<T where T: AnyObject>(results: T) -> [NSObject: AnyObject] {
        let userInfo: [String: AnyObject] = [
            UserInfo.Results:results
        ];
        
        return userInfo;
    }
    
    public class func buildUserInfoFailure(error: NSError, isCancelled: Bool) -> [NSObject: AnyObject] {
        let userInfo: [String: AnyObject] = [
            UserInfo.Error: error,
            UserInfo.IsCancelled: isCancelled
        ];
        
        return userInfo;
    }
    
    private class func getUserInfoForKey<T>(notification: NSNotification, key: String) -> T? {
        let userInfo: [NSObject: AnyObject] = notification.userInfo as [NSObject: AnyObject]!;
        
        var ret: T? = nil;
        
        if let value = userInfo[key] {
            ret = value as? T
        }
        
        return ret;
    }
    
    public class func results<T>(notification: NSNotification) -> T? {
        return getUserInfoForKey(notification, key: UserInfo.Results);
    }
    
    public class func error(notification: NSNotification) -> NSError? {
        return getUserInfoForKey(notification, key: UserInfo.Error);
    }
    
    public class func isCancelled(notification: NSNotification) -> Bool? {
        return getUserInfoForKey(notification, key: UserInfo.IsCancelled);
    }
}
```

It provides an elegant facade to build notifications and retrieve user’s info thanks to the helper method.

Now, in the success/failure callbacks at task level, I've just to call the following:

```swift
self.success { (value: Array<Repo>) -> Void in
    let userInfo: [NSObject: AnyObject] = OnQueryListReposDidFinish.buildUserInfoSuccess(value as AnyObject);
    Kugel.publish(OnQueryListReposDidFinish.Name, object: self, userInfo:userInfo);
}.failure { (error: NSError?, isCancelled: Bool) -> Void in
    let userInfo: [NSObject: AnyObject] = OnQueryListReposDidFinish.buildUserInfoFailure(error!, isCancelled: isCancelled);
    Kugel.publish(OnQueryListReposDidFinish.Name, object: self, userInfo:userInfo);
}
```

Finally, just register a component (here, for example, a view controller) to be notified, in the following way:

```swift
class /*MyCustom*/ViewController: /*Super*/ViewController/*, {{optional protocols}}*/ {
    
    // ...
    
    // MARK: - Lifecycle
    
    override func viewDidLoad() {
        super.viewDidLoad()
        
        // ...
        
        Kugel.subscribe(self, name: OnQueryListReposDidFinish.Name, selector: "onQueryListReposDidFinish:");
    }
    
    deinit {
        Kugel.unsubscribeAll(self);
    }
    
    // MARK: - Notifications management
    
    func onQueryListReposDidFinish(notification: NSNotification) {
        let query: QueryListRepos = notification.object as! QueryListRepos;
        let results: Array<Repo>? = OnQueryListReposDidFinish.results(notification);
        let error: NSError? = OnQueryListReposDidFinish.error(notification);
        let isCancelled: Bool? = OnQueryListReposDidFinish.isCancelled(notification);
        
        // TODO: deal with notification
    }
    
    // ...
}
```

After that, a component can be notified and can handle data passing through the notification (and don't forget to unregister itself in the `deinit` method).