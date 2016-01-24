# REST Client

To achieve HTTP networking in Swift, I chose to use the famous libraries all around the ecosystem: [Alamofire](https://github.com/Alamofire/Alamofire).

![Alamofire logo](https://raw.githubusercontent.com/Alamofire/Alamofire/assets/alamofire.png)

Alamofire
 
* is very complete
* has a fluent API
* is very well unit tested and documented
* has a cURL debug output (very nice tip)

Coming from a world of Android and Retrofit, I love a clean API service definition in a dedicated file.
Following the Alamofire documentation, we can see, in the [CRUD & Authorization section](https://github.com/Alamofire/Alamofire#crud--authorization), that it's possible to define a Swift `enum` with methods matching the API service.
This enum must extend the `URLRequestConvertible` protocol.

What we've got is a clean, readable, maintainable file bringing together all the needed API call methods, such as:

```swift
import Alamofire

enum ApiService: URLRequestConvertible {
    static let baseURLString = "https://api.github.com"
    
    // MARK: API methods definitions
    
    case ListRepos(user: String, sort: ListReposSort?);
    
    // MARK: Parameters values for API methods
    
    enum ListReposSort {
        case DESC;
        case ASC;
        var value: String {
            switch self {
            case .ASC:
                return "asc";
            case .DESC:
                return "desc";
            }
        }
    }
    
    // MARK: Verb definition according to API method
    
    var method: Alamofire.Method {
        switch self {
        case .ListRepos:
            return .GET;
        }
    }
    
    // MARK: Path definition according to API method
    
    var path: (lastSegmentPath: String, parameters: [String: AnyObject]?) {
        switch self {
        case .ListRepos(let user, let sort) where sort != nil:
            return ("/users/\(user)/repos", ["sort": sort!.value]);
        case .ListRepos(let user, _):
            return ("/users/\(user)/repos", nil);
        }
    }
    
    // MARK: URLRequestConvertible
    
    var URLRequest: NSMutableURLRequest {
        let URL = NSURL(string: ApiService.baseURLString)!;
        let mutableURLRequest = NSMutableURLRequest(URL: URL.URLByAppendingPathComponent(path.lastSegmentPath));
        mutableURLRequest.HTTPMethod = method.rawValue;
        let encoding = Alamofire.ParameterEncoding.URL;
        
        return encoding.encode(mutableURLRequest, parameters: path.parameters).0;
    }
}
```

Now just use it with Alamofire as follows:

```swift
Alamofire.request(ApiService.ListRepos(user: "RoRoche", sort: ApiService.ListReposSort.DESC))
```

Here we have in a single file:

* the API base URL
* the available methods
* for each method, its parameters and the way to build its path
* for each method, the HTTP Verb to use

The way to use it could vary according to the developer's philosophy or/and needs:

* it could be a "resource-oriented" file (such as in AngularJS `resources` concept ; such as in Alamofire CRUD section of documentation)
* it could distinguish authentificated calls
* an enum file could correspond to one API method
* etc.

Conclusion: at this step, we have an elegant way to define REST API calls.

But now, we have to consider dealing with the data obtained via the API.
Here is the moment to talk about how to parse data (JSON content in this case).

# Parsing data

To parse JSON data, I chose to use [ObjectMapper](https://github.com/Hearst-DD/ObjectMapper).
It's a well-known library in the Swift ecosystem.

The reason why I chose this one is for the following features:

* it has a two-binding between JSON and objects
* it can deal with nested objects
* it manages subclasses
* it manages generic objects
* it has ability to transform input data to specific outputs

A `class`or `struct` simply has to respond to `Mappable` protocol by implementing:

```swift
    init?(_ map: Map)
    mutating func mapping(map: Map)
```

So it's possible to define variables with a given name to map a JSON key with a different name (could be convenient for specific needs).

First, I define the data model to parse: here, a `Repo` class such as:

```swift
class Repo {
    var id: Int?;
    var name: String?;
    var owner: String?;
    var avatarUrl: String?;
    var desc: String?;
    var createdAt: String?;
    var gitUrl: String?;
    var cloneUrl: String?;
}
```

Then, I make it respond to the `Mappable` protocol thanks to the following code:

```swift
    required init?(_ map: Map) {
    }
    
    func mapping(map: Map) {
        id          <- map["id"];
        name        <- map["name"];
        owner       <- map["owner.login"];
        avatarUrl   <- map["owner.avatar_url"];
        desc        <- map["description"];
        createdAt   <- map["created_at"];
        gitUrl      <- map["git_url"];
        cloneUrl    <- map["clone_url"];
    }
```

Here is the ObjectMapper specific code. After that, the code to call the REST API through Alamofire and parse the results is the following:

```swift
        Alamofire.request(ApiService.ListRepos(user: user, sort: ApiService.ListReposSort.DESC))
            .responseJSON { response in
                if let JSON = response.result.value {
                    let repos = Mapper<Repo>().mapArray(JSON);
                    // deal with result
                }
        }
```

Now, a very personal point of view: I love separating logical layers to specific files/classes. Here we have two concepts:

* on the one hand, a very simple object model, just defining variables
* on the other hand, a specific mapping job responding to a peculiar protocol, with a dedicated method

That's where I'd like to introduce the Swift _extensions_ (powerful and interesting) concept.
It relies on the ability to add a behavior (i.e., functions) to a given class. Luckily, just what I described before!

So, I decided to create a new Swift file named `RepoDTO.swift` (the "DTO" notation references the DTO pattern commonly used in Web projects). It declares the `extension Repo` and declares the response to the `Mappable` protocol.
It just contains the implementation of the `mapping(map: Map)` function. I'd like to include the `Mappable.init` but such a required initializer must be located inside the original class.

I know that it's typically a point of discussion:

* some developers prefer to view all the API of a class in a single file
* personally, I like to decouple logical segments in dedicated files to write lesser but more meaningful files

I guess the introduction of CoreData concepts and code generation would show that it can be helpful to maintain such dedicated files, instead of fighting with diff tools to revert these "custom" code segments.

Considering Xcode organization advantages: it allows us to create groups matching the following logic:

```
	{{ProjectName}}
	|_ 	{{ProjectMainFolder}}
		|_	Model
			|_	Repo.swift
		|_ REST
			|_	ApiService.swift
			|_ DTO
				|_	RepoDTO.swift

```

N.B.: An extension is provided ([AlamofireObjectMapper](https://github.com/tristanhimmelman/AlamofireObjectMapper)) to use ObjectMapper to convert Alamofire responses.