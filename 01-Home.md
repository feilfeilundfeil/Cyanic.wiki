# Cyanic: Reactive, state-driven UI.

Cyanic is an iOS framework created at Feil, Feil, & Feil GmbH (FFUF) in response to a need for state-driven UI. It borrows heavily
from the concepts of Airbnb's [MvRx](https://github.com/airbnb/MvRx) framework (which our Android developers use) to create a very similar
code base with Android thereby unifying the business logic in both platforms. We use this framework to create complex, performant, and reactive
screens in our projects.

Cyanic is built on top of the following technologies and libraries:
* [Swift](https://swift.org)
* [UICollectionView](https://developer.apple.com/documentation/uikit/uicollectionview)
* [UITableView](https://developer.apple.com/documentation/uikit/uitableview)
* [RxSwift](https://github.com/ReactiveX/RxSwift)
* [RxDataSources](https://github.com/RxSwiftCommunity/RxDataSources)
* [Epoxy](https://github.com/airbnb/Epoxy) and [MvRx](https://github.com/airbnb/MvRx) (concept)
* [LayoutKit](http://layoutkit.org)
* [Sourcery](https://github.com/krzysztofzablocki/Sourcery)

## Note to the Community

Cyanic was heavily inspired by MvRx therefore, it borrows heavily from its API and overall concept. Feil, Feil, & Feil GmbH created Cyanic with the goal of improving quality of life for our iOS team. This framework allows our iOS team to have a similar code base as our Android team (who use MvRx).

# [Core Concepts](https://github.com/feilfeilundfeil/Cyanic/wiki/Core-Concepts)

In-depth explanation of the important aspects of Cyanic.

# [Using UICollectionView/UITableView with Cyanic](https://github.com/feilfeilundfeil/Cyanic/wiki/Using-UICollectionView-and-UITableView-with-Cyanic)

In-depth explanation of the core concepts of using the UICollectionView/UITableView implementations in Cyanic

# [Creating custom Components powered by Sourcery 🌈](https://github.com/feilfeilundfeil/Cyanic/wiki/Creating-custom-Components-powered-by-Sourcery-🌈)

A short tutorial on how to leverage Sourcery to automatically create the boilerplate code needed for custom Component integration with Cyanic 