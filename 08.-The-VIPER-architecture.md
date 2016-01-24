Key concepts to grasp in this section are the following:

* Single responsability principle
   * <http://www.objectmentor.com/resources/articles/srp.pdf>
* Test driven development (TDD)
* Behavior driven development (BDD)
* Protocol-Oriented Programming (POP)
    * <https://developer.apple.com/videos/play/wwdc2015-408/>
    * <http://code.tutsplus.com/tutorials/protocol-oriented-programming-in-swift-2--cms-24979>

This section is mainly based on the following article [<https://www.objc.io/issues/13-architecture/viper/>].

### But what is VIPER?

> VIPER is an application of [Clean Architecture](https://blog.8thlight.com/uncle-bob/2012/08/13/the-clean-architecture.html) to iOS apps. The word VIPER is a backronym for View, Interactor, Presenter, Entity, and Routing.

![VIPER illustration](https://www.objc.io/images/issue-13/2014-06-07-viper-intro-0a53d9f8.jpg)

The first assessments we could establish after looking at Apple’s ViewController design are the following:

> * It has multi responsibility (data sourcing, delegation, view interaction, data presentation).
> * Commonly, it is business logic in developers’ mind.
> * It's tightly coupled to the view (it manages a specific lifecycle).

Leading to a massive file that is very difficult (impossible?) to test.

It's commonly hard to understand and review the code of these classes.

The main idea of the clean architecture is to structure the code to distinguish:

* the framework we are leaning on,
* the UI we present to the end user,
* the external entities (coming from a remote server for example).

Following these principles, the code becomes:

* easy to read,
* easy to understand, 
* easy to test, 
* easy to maintain.

And thanks to the VIPER architecture, we are now considering a new unmentioned issue: the navigation (the way we are routing between screens).

So, the key concepts to understund concerning VIPER are:

* Module    
    * It gathers all the VIPER concepts to a specific place that corresponds to a specific use case of the application
* View
    * Shows content provided by the presenter
    * Catches user's interactions and notifies it to the presenter
* Presenter
    * Knows nothing about the UI but knows the logic to format data to display
    * Is notified by the view about actions and dispatch them such as:
        * a navigation should start: it asks to the routing (a.k.a. "wireframe")
        * a request should start: it sends this command to the interactor
* Interactor
    * Specific job to respond to a single use case
    * Requests data managers to load data from network and/or from local storage
    * Works with simple objects
* Entities (a.k.a. "data managers")
    * Is called by the interactor, handles the job and encapsulates entities to provide it as a result to the interactor
    * Knows if data should be loaded from local storage or from a remote server
* Routing (a.k.a. "wireframe")
    * Is responsible for setting up all the pieces of a given module
    * Knows how to navigate from this module
    * Is responsible for transitions animations

A convenient way to write a new module is to begin by developing its interactor first, and then the presenter.

It's very easy to test since we could test each concept independently, and we just have to provide "mock" objects for the concepts it interacts with.

An elegant tool to set up modules easily is "Boa" (<https://github.com/team-supercharge/boa>).
With a simple command line, we can add a new module to our project.
It's pretty much the same as the "Viper Module Generator" (<https://github.com/teambox/viper-module-generator>). Both are relevant. Both are complementary as well. The first provides a common structure for all the modules, and then the dedicated folders for each module. The second sets up a clear distinction between the local data manager and the API data manager.

I'll combine these tools by adding a new module using "Boa" and distinguishing data managers in the "Viper Module Generator" way.

Let's add our first module:

* we go to the root directory of our project
* enter the project directory
* type the following command line to start a "Boa" project:

```
$ boa init
```

* fill the form with specific information about the project
* type the following command line to add a specific module

```
$ vipergen generate ListRepoModule --path=.
```

* add it to the Xcode project structure (with the "Copy items if needed" checked)

And here we have a clear and clean code structure, providing all we need to develop our use cases.

As a way to communicate between interactors and data stores, I'll define such "callback" enum:

```swift
enum ListRepoModuleLocalDataManagerDeleteReposResult {
    case Success(deleted: NSNumber);
    case Failure(error: NSError);
}
```

and then declare the function with a callback parameter as follows:

```swift
func deleteRepos(user: String, completionHandler: (ListRepoModuleLocalDataManagerDeleteReposResult) -> Void);
```

That will be called like this:

```swift
localDatamanager?.deleteRepos(user) {
    [unowned self](result) -> Void in

    switch(result) {
        case .Success(_):
            self.saveRepos(user, repos: repos, pulledToRefresh: pulledToRefresh);
            break;
        case .Failure(let error):
            self.presenter?.presentError(error);
            break;
        }
    }
```

Following POP guidelines, we'll be able to test such piece of code easily by mocking function and providing results.