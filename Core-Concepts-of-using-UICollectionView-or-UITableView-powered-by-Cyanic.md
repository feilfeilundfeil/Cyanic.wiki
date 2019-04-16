In addition to the concepts of `State` and `ViewModel`, in order to implement a UICollectionView / UITableView powered by Cyanic, you must understand the following data structures:

* Component
* ComponentLayout
* ComponentCell
* ComponentViewController

## Component

Component is a UI data model. It should contain relevant information necessary to render your screen. Things like `backgroundColor`, `text`, `font`, `insets`, etc are defined here. Component should hold information that the ComponentLayout will need to create the necessary UIViews

Some requirements when creating custom Components:

* Must have a unique id.
* Must be Hashable (RxDataSources uses Component(s) to determine what to diff). The Component protocol already conforms to Hashable.

## ComponentLayout

ComponentLayout functions as the blueprint of the content you wish to display and in what manner. It leverages LayoutKit to define the size, location and characteristics of the subviews its Component represents. Think of 
ComponentLayout as the Xib or UIView subclass (if you do programmatic views) where you define your subviews.

Please look at [LayoutKit](http://layoutkit.org) for a detailed explanation.

## CollectionComponentCell & TableComponentCell

CollectionComponentCell & TableComponentCell are relatively simple UICollectionViewCell & UITableViewCell subclasses, respectively. They overrides specific UIKit methods to leverage LayoutKit and makes use of the background thread to size and arrange the subviews created by ComponentLayout. You probably don't need to
subclass this, just note that it serves as the root UIView.

## ComponentsController

ComponentsController is the data structure that handles the array logic to display on the ComponentViewController. It manages an array of AnyComponents which is the data source for the UICollectionView. 

If you use our Sourcery templates, it is also the data structure that Sourcery extends to automatically create methods based on custom Components. 

## ComponentViewController

**ComponentViewController** is a subclass of UIViewController implemented with Rx related logic to lay down the foundation of a State-driven UICollectionView/UITableView. 

Its two subclasses **CollectionComponentViewController** and **TableComponentViewController** also laydown the foundation for implementing UICollectionView and UITableView, respectively. 

CollectioComponentViewController has two subclasses:
* SingleSectionCollectionComponentViewController
* MultiSectionCollectionComponentViewController

TableComponentViewController has two subclasses:
* SingleSectionTableComponentViewController
* MultiSectionTableComponentViewController

## SingleSectionComponentViewController

The SingleSectionCollectionComponentViewController/SingleSectionTableComponentViewController are designed to be used where you want to implement a UICollectionView/UITableView with one section.

The two SingleSectionComponentViewController classes have a method called `buildComponents`. Like `invalidate`, this method is called when ViewModel(s) State changes, therefore this method should be overridden and your logic to add Components to the mutable `ComponentsController` argument should reside here. 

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

The MultiSectionCollectionComponentViewController/MultiSectionTableComponentViewController are designed to be used where you want to implement a UICollectionView/UITableView with one or more sections with supplementary/header views.

The two MultiSectionComponentViewController classes have a method called `buildSections`. Like `invalidate`, this method is called when ViewModel(s) State changes, therefore this method should be overridden and your logic to add Components to the mutable `MultiSectionController` argument should reside here. 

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
                sectionController.staticTextComponent { (component: inout StaticTextComponent) -> Void in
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