Let's talk about testing now. Here I introduced two coupled libraries: [Nimble](https://github.com/Quick/Nimble) (for fluent assertions API) and [Quick](https://github.com/Quick/Quick) (to write tests in a BDD way).

![Quick logo](https://camo.githubusercontent.com/bcd71a03c67bd89a4cfc390c7c22cc4f06db91b1/687474703a2f2f662e636c2e6c792f6974656d732f30723145313932433152306232673251336832772f517569636b4c6f676f5f436f6c6f722e706e67)

I'll present them through a concrete test case of the `ListRepoModuleInteractor` class.

Thanks to the VIPER architecture, I'll mock all the surrounding concepts (`Presenter`, `DataManager`) to achieve the expected behavior.

So, I begin by writing the skeleton of my test case:

```swift
class SpecListRepoModuleInteractor: QuickSpec {
    
    override func spec() {
        context("if it is the perfect nominal case") {
            it("needs to call all the functions in the scenario") {
                // write assertions
            }
        }
    }
    
}
```

First, we must inherit from the `QuickSpec` class (that itself extends `XCTestCase` class).
Then, we have to override the `spec()` function so that our tests are launched. Now we could write the tests in the BDD way (describing the context, the needs and writing the suitable assertions).

Now, we need to mock the playing components. Thanks to the POP, I simply have to respond to the specified protocols.

* The presenter:

```swift
class Mock_ListRepoModulePresenter: ListRepoModuleInteractorOutputProtocol {
    init() {}
    
    var presentLoadingFromNetworkWasCalled: Bool = false;
    var presentLoadingFromNetworkPulledToRefresh: Bool = false;
    func presentLoadingFromNetwork(pulledToRefresh: Bool) {
        presentLoadingFromNetworkWasCalled = true;
        presentLoadingFromNetworkPulledToRefresh = pulledToRefresh;
    }
    
    var presentLoadingFromDatabaseWasCalled: Bool = false;
    var presentLoadingFromDatabasePulledToRefresh: Bool = false;
    func presentLoadingFromDatabase(pulledToRefresh: Bool) {
        presentLoadingFromDatabaseWasCalled = true;
        presentLoadingFromDatabasePulledToRefresh = pulledToRefresh;
    }
    
    var presentReposWasCalled: Bool = false;
    var presentReposRepos: Array<Repo> = [];
    var presentReposPulledToRefresh: Bool = false;
    func presentRepos(repos: Array<Repo>, pulledToRefresh: Bool) {
        presentReposWasCalled = true;
        presentReposRepos = repos;
        presentReposPulledToRefresh = pulledToRefresh;
    }
    
    var presentErrorWasCalled: Bool = false;
    func presentError(error: NSError) {
        presentErrorWasCalled = true;
    }
}
```

* The API data manager:

```swift
class Mock_ListRepoModuleAPIDataManager: ListRepoModuleAPIDataManagerInputProtocol {
    
    var mockRepos: Array<RepoDTO> = Array<RepoDTO>();
    init() {
        let repo: RepoDTO = RepoDTO();
        repo.id = 1;
        repo.name = "test";
        
        mockRepos.append(repo);
    }
    
    var getReposWasCalled: Bool = false;
    var getReposUser: String = "";
    func getRepos(user: String, completionHandler: (ListRepoModuleAPIDataManagerGetReposResult) -> Void) {
        getReposWasCalled = true;
        getReposUser = user;
        
        // returns mock repos
        completionHandler(ListRepoModuleAPIDataManagerGetReposResult.Success(repos: self.mockRepos));
    }
}
```

* The local data manager:

```swift
class Mock_ListRepoModuleLocalDatamanager: ListRepoModuleLocalDataManagerInputProtocol {
    var mockRepos: Array<Repo> = Array<Repo>();
    init() {
        let repo: Repo = Repo();
        mockRepos.append(repo);
    }
    
    var deleteReposWasCalled: Bool = false;
    var deleteReposUser: String = "";
    func deleteRepos(user: String, completionHandler: (ListRepoModuleLocalDataManagerDeleteReposResult) -> Void) {
        deleteReposWasCalled = true;
        deleteReposUser = user;
        completionHandler(ListRepoModuleLocalDataManagerDeleteReposResult.Success(deleted: 1));
    }
    
    var saveReposWasCalled: Bool = false;
    func saveRepos(repos: Array<RepoDTO>, completionHandler: (ListRepoModuleLocalDataManagerSaveReposResult) -> Void) {
        saveReposWasCalled = true;
        completionHandler(ListRepoModuleLocalDataManagerSaveReposResult.Success());
    }
    
    var getReposWasCalled: Bool = false;
    var getReposUser: String = "";
    func getRepos(user: String, completionHandler: (ListRepoModuleLocalDataManagerGetReposResult) -> Void) {
        getReposWasCalled = true;
        getReposUser = user;
        
        // returns mock repos
        completionHandler(ListRepoModuleLocalDataManagerGetReposResult.Success(repos: self.mockRepos));
    }
}
```

And now, the `spec` function becomes the following:

```swift
override func spec() {
    describe("When user asks for loading repos") {
        context("and when it is the perfect nominal case") {
            let interactor: ListRepoModuleInteractorInputProtocol = ListRepoModuleInteractor();
            let presenter: Mock_ListRepoModulePresenter = Mock_ListRepoModulePresenter();
            let APIDataManager: Mock_ListRepoModuleAPIDataManager = Mock_ListRepoModuleAPIDataManager();
            let localDatamanager: Mock_ListRepoModuleLocalDatamanager = Mock_ListRepoModuleLocalDatamanager();
            
            beforeEach {
                // given
                interactor.presenter = presenter;
                interactor.APIDataManager = APIDataManager;
                interactor.localDatamanager = localDatamanager;
                
                // when
                interactor.loadRepos("test", pulledToRefresh: false);
            }
            
            it("needs to call all the functions in the scenario") {
                // then
                
                // APIDataManager
                expect(APIDataManager.getReposWasCalled).to(beTrue());
                expect(APIDataManager.getReposUser).to(equal("test"));
                
                // localDatamanager
                expect(localDatamanager.deleteReposWasCalled).to(beTrue());
                expect(localDatamanager.deleteReposUser).to(equal("test"));
                
                expect(localDatamanager.saveReposWasCalled).to(beTrue());
                
                expect(localDatamanager.getReposWasCalled).to(beTrue());
                expect(localDatamanager.getReposUser).to(equal("test"));
                
                // presenter
                expect(presenter.presentLoadingFromNetworkWasCalled).to(beTrue());
                expect(presenter.presentLoadingFromNetworkPulledToRefresh).to(beFalse());
                
                expect(presenter.presentLoadingFromDatabaseWasCalled).to(beTrue());
                expect(presenter.presentLoadingFromDatabasePulledToRefresh).to(beFalse());
                
                expect(presenter.presentReposWasCalled).to(beTrue());
                expect(presenter.presentReposRepos).to(equal(localDatamanager.mockRepos));
                expect(presenter.presentReposPulledToRefresh).to(beFalse());
                
                expect(presenter.presentErrorWasCalled).to(beFalse());
            }
        }
    }
}
```

And all the assertions pass successfully!

> A little note about mocking in Swift is that we could have a look to the following library: <https://github.com/mflint/SwiftMock>. It's still under development but it provides a great answer to the traditional mocking and stubbing requirements when writing tests.