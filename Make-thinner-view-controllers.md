One of the most common issues in iOS development is a view controller becoming more and more massive.
Especially, when using a `UITableView`, the view controller inflates hugely (considering _dataSource_ and _delegate_ methods).

There already are articles talking about techniques to refactor code of view controllers:

* <https://www.objc.io/issues/1-view-controllers/lighter-view-controllers/>
* <http://clean-swift.com/refactoring-table-view-data-source-and-delegate-methods/>

Another way to slim it down is to focus on business (specific) code and to delegate the boilerplate code to a useful library: [Hakuba](https://github.com/nghialv/Hakuba).

The main idea is to remove the `UITableViewDataSource` and `UITableViewDelegate` protocols from our view controller.
An instance of `Hakuba` will do this job for us.
But we have to configure this instance so that it can achieve this goal.

First, as usual, we will have to define a `UITableViewCell` subclass with its corresponding `.xib` file. But this time, it has to subclass `MYTableViewCell`.

The next step is to define a model class that extends `MYCellModel`. Here we want to display a label and load an image from a remote URL. So, our model is the following:

```swift
class RepoCellModel : MYCellModel {
    let avatarUrl: String;
    let name: String;
    
    init(
        avatarUrl: String,
        name: String,
        selectionHandler: MYSelectionHandler) {
            
            self.avatarUrl = avatarUrl;
            self.name = name;
            
            super.init(cell: RepoCell.self, height: 57, selectionHandler: selectionHandler)
    }
}
```

And our cell just has to override the `configureCell` function as follows:

```swift
class RepoCell: MYTableViewCell {
    
    @IBOutlet weak var imageViewAvatar: UIImageView!
    @IBOutlet weak var labelName: UILabel!
    
    override func configureCell(cellModel: MYCellModel) {
        super.configureCell(cellModel);
        
        if let repoCellModel: RepoCellModel = (cellModel as? RepoCellModel) {
            
            imageViewAvatar.kf_setImageWithURL(NSURL(string: repoCellModel.avatarUrl)!,
                placeholderImage: UIImage(named: "Git_icon"),
                optionsInfo: [.Transition(ImageTransition.Fade(1))]
            );
            
            imageViewAvatar.kf_showIndicatorWhenLoading = true;
            
            labelName.text = repoCellModel.name;
            
        }
    }
}
```

N.B.: here we use the popular and powerful [Kingfisher](https://github.com/onevcat/Kingfisher) library to download image from a remote URL.

In fact, here is just what I could call a "good practice" for code structure with a relevant template of "MV" part of the "MVC" pattern.

But now come the great benefits of Hakuba: let's go into the view controller.

The first point is that we don't have to subclass the `UITableViewController` and override the _dataSource_ and _delegate_ methods anymore.
We just define an outlet for our table view. To populate it, we simply define, for each row to display, an instance of our `RepoCellModel` and set it to the main section of our table view thanks to the `Hakuba` instance. Here is the code:

```swift
func resetRepoCellModels() {
    var cellModels: Array<RepoCellModel> = Array<RepoCellModel>();

    for repo: Repo in self.data {
        let cellModel: RepoCellModel = RepoCellModel(avatarUrl: repo.avatarUrl!, name: repo.name!) { _ in
            print("on click item");
        };
    
        cellModels.append(cellModel);
    }
    
    self.hakuba[0].reset(cellModels)
        .slide(.Fade);
}
```

Conclusion: the rows are displayed in our table view with a nice fade transition and the click event is managed by `Hakuba`, calling the selection handler we've defined. 

Target met: our view controller is definitely thinner!