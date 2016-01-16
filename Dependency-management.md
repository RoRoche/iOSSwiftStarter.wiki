To manage the dependencies to various tools and libraries our project will rely on, I chose to use [CocoaPods](https://cocoapods.org/) .

First of all, I had to install it via:

```
$ sudo gem install cocoapods
```

Then I ran the following command in the root directory of the project:

```
$ pod init
```

It creates the corresponding file named `Podfile`, where to put the dependencies.

Just describe each one in the following way:

```
platform :ios, '8.0'
use_frameworks!

target 'MyApp' do
  pod '{{LibraryName}}', '~> {{LibraryVersion}}'
end
```

Then running

```
$ pod install
```

will download each one in the `Pods` directory.

Then, the project must be opened thanks to the following command line:

```
open {{Project_Name}}.xcworkspace
```