In addition to the concepts of `State` and `ViewModel`, in order to implement a `UICollectionView`/`UITableView` powered by Cyanic, you must understand the following data structures:

* `Component`
* `ComponentLayout`
* `ComponentCell`
* `ComponentViewController`

## Component

`Component` is a UI data model. It should contain relevant information necessary to render your screen. Properties like `backgroundColor`, `text`, `font`, `insets`, etc are defined here. `Component` should hold information that the `ComponentLayout` will need to create the necessary UIViews

Some requirements when creating custom Component(s):

* Must have a unique id. (Different Component types may share the same id)
* Must be `Hashable` (RxDataSources uses Component(s) to determine what to diff). The `Component` protocol already conforms to `Hashable`.

## ComponentLayout

`ComponentLayout` functions as the blueprint of the content you wish to display and in what manner. It leverages LayoutKit to define the size, location and characteristics of the subviews its `Component` represents. Think of 
`ComponentLayout` as the Xib or UIView subclass (if you do programmatic views) where you define your subviews.

Please look at [LayoutKit](http://layoutkit.org) for a detailed explanation.

## CollectionComponentCell & TableComponentCell

`CollectionComponentCell` & `TableComponentCell` are relatively simple `UICollectionViewCell` & `UITableViewCell` subclasses, respectively. They overrides specific UIKit methods to leverage LayoutKit and makes use of the background thread to size and arrange the subviews created by `ComponentLayout`. You probably don't need to
subclass this, just note that it serves as the root UIView.

## ComponentsController, SectionController & MultiSectionController

As iOS developers, you know that UICollectionView/UITableView are essentially built on top of some sort of Array of objects. The following structs are abstractions over the Array you're building for UICollectionViews/UITableViews.

* [ComponentsController](https://github.com/feilfeilundfeil/Cyanic/blob/master/Sources/Utilities/ComponentsController.swift)
* [SectionController](https://github.com/feilfeilundfeil/Cyanic/blob/master/Sources/Utilities/SectionController.swift)
* [MultiSectionController](https://github.com/feilfeilundfeil/Cyanic/blob/master/Sources/Utilities/MultiSectionController.swift)

### ComponentsController
`ComponentsController` is struct that manages the Array of objects that are displayed on UICollectionView/UITableView as items/rows. `ComponentsController` essentially functions as the data source for a section in a UICollectionView/UITableView.

### SectionController
`SectionController` is a struct that builds on top of `ComponentsController`. It manages two things:

* The `Component` that represents the supplementary view (in UICollectionViews) or the header (in UITableView)
* One `ComponentsController` which manages the Array of objects that will be displayed as the items/rows in the
section the `SectionController` represents.

`SectionController` essentially functions as the data source for a section in a UICollectionView/UITableView that displays a supplementary view (in a UICollectionView) or header (in a UITableView)

### MultiSectionController
`MultiSectionController` is a struct that manages multiple `SectionControllers`. It essentially functions the data source for UICollectionViews/UITableViews that contain multiple sections AND display supplementary views or headers in each section.

If you annotate your custom `Components` with the proper annotations as defined in the [tutorial](https://github.com/feilfeilundfeil/Cyanic/wiki/Creating-custom-Components-powered-by-Sourcery-🌈), Sourcery will generate extensions for `ComponentsController` and `SectionController` that allow them to create your custom `Components`.

## ComponentViewController

`ComponentViewController` is a subclass of UIViewController implemented with Rx related logic to lay down the foundation of a State-driven UICollectionView/UITableView. 

Its two subclasses `CollectionComponentViewController` and `TableComponentViewController` build on the foundation created by `ComponentViewController` by conforming to UICollectionViewDelegate/UITableViewDelegate, respectively and implementing functions that are deemed common for the subclasses. 

`CollectioComponentViewController` has two subclasses:
* SingleSectionCollectionComponentViewController
* MultiSectionCollectionComponentViewController

`TableComponentViewController` has two subclasses:
* SingleSectionTableComponentViewController
* MultiSectionTableComponentViewController

## SingleSectionComponentViewControllers

The SingleSectionComponentViewController subclasses are designed to be used where you want to implement a UICollectionView/UITableView with one section.

Both classes have a method called `buildComponents`. Like `invalidate`, this method is called when any of the `ViewModels` in the `viewModels` array has a change in their `State`, therefore this method should be overridden with your logic to add Components to the mutable `ComponentsController` argument. 

This method is executed in a background thread.

A relatively simple example:
```swift
class YourComponentVC: SingleSectionCollectionComponentViewController {

    ... other stuff ...
    
    override var viewModels: [AnyViewModel] {
        return [
            yourViewModel
        ]
    }

    override func buildComponents(_ componentsController: inout ComponentsController) { 
        // This is called in a background thread 
        withState(yourViewModel) { (currentState: YourState) -> Void in
            componentsController.staticTextComponent {
                $0.id = "First static component"
                $0.text = Text.unattributed("Hello, World")
            }
            
            componentsController.buttonComponent {
                let id: String = "Button"
                $0.id = id
                $0.title = Text.unattributed(id)
                $0.height = 44.0
                $0.onTap = { print("Hello World, \(id)") }
            }
            
            if currentState.baz { // YourState.baz is a Bool
                componentsController.staticTextComponent { // This will only show when state.baz == true
                    $0.id = "Super secret text"
                    $0.text = Text.unattributed("Hello, World. I'm only shown sometimes")
                }
            }
            
        }
    }
}
```

## MultiSectionComponentViewController

The MultiSectionComponentViewController subclasses are designed to be used where you want to implement a UICollectionView/UITableView with one or more sections with supplementary/header views.

Both classes have a method called `buildSections`. Like `invalidate`, this method is called when any of the `ViewModels` in the `viewModels` array has a change in their `State`, therefore this method should be overridden with your logic to add Components to the mutable `MultiSectionController` argument. 

This method is executed in a background thread.

A relatively simple example:
```swift
class YourComponentVC: MultiSectionCollectionComponentViewController {

    ... other stuff ...
    
    override var viewModels: [AnyViewModel] {
        return [
            yourViewModel
        ]
    }

    override func buildSections(_ sectionsController: inout MultiSectionController) { 
        // This is called in a background thread 
        withState(yourViewModel) { (currentState: YourState) -> Void in
            sectionsController.sectionController { (sectionController: inout SectionController) -> Void in
                sectionController.staticTextComponent(for: .header) { (component: inout StaticTextComponent) -> Void in
                        let id: String = "First Section"
                        component.id = id
                        component.insets = UIEdgeInsets(top: 5.0, left: 10.0, bottom: 5.0, right: 5.0)
                        component.text = Text.unattributed(id)
                    }
                )
                
                sectionController.buildComponents { (componentsController: inout ComponentsController) -> Void in
                    for number in 1...3 {
                        componentsController.staticTextComponent { (component: inout StaticTextComponent) -> Void in
                            component.id = "Sample \(number)"
                            component.insets = UIEdgeInsets(top: 5.0, left: 10.0, bottom: 5.0, right: 5.0)
                            component.text = Text.unattributed("Hello, this is a component in the first Section")
                        }
                    }
                }
            }   
        }
    }
}
```

# Class hierarchy of ComponentViewController
![ComponentViewController Class Hierarchy](https://github.com/feilfeilundfeil/Cyanic/blob/master/ComponentViewController-Class-Hierarchy.png)