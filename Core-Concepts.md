## State

`State` is a protocol that should only be adopted by `struct` data structures to enforce value semantics and to make mutations explicit. The `ViewModel` is a generic class based on the `State` it is managing. **Only the ViewModel can mutate** the `State` it is managing.

`State` is initialized with the ViewModel, in fact, the initializer for a ViewModel is `init(initialState:)`

## ViewModel 

We understand that `ViewModel` in iOS is so generic, that it can mean a lot of things. But in Cyanic, `ViewModel` functions like a business logic controller. We decided to keep the name `ViewModel` so communication with our Android team is easier.

It executes/delegates business logic related to its screen and mutates its `State` accordingly.

### Accessing State

There are two ways to access a ViewModel's `State`:
* ViewModel's `withState` method (will be described in detail in the ViewModel section)
  * Executed in a background thread
  
  A ViewModel's state can be accessed via its `withState` method:
  ```swift
  yourViewModel.withState { (state: YourState) -> Void in
      ... your logic here ...
  }
  ```

  Identical to [MvRx](https://github.com/airbnb/MvRx/wiki#accessing-state), the `ViewModel`'s `withState` method   is run asynchronously in a background thread where all pending `setState` closures are executed before any `withState` closures are run to ensure your reads have the latest instance of `State`

  For example:
  ```swift
  // state.foo == "Hi"

  yourViewModel.withState { (state: YourState) -> Void in
      print(state.foo) 
  }

  yourViewModel.setState { (state: inout YourState) -> Void in
      state.foo = "Hello, World!"
  }

  yourViewModel.withState { (state: YourState) -> Void in
      print(state.foo)
  }
  // "Hello, World!"
  // "Hello, World!"
  ```
* Global method `withState`
  * Executed in the current thread synchronously

  Accessing `State` with the global `withState` method overloads:
  ```swift
  withState(yourViewModel, yourOtherViewModel) { ... }

  withState(yourViewModel, yourOtherViewModel, yourThirdViewModel) { ... }

  withState(yourViewModel, yourOtherViewModel, yourThirdViewModel, yourFourthViewModel) { ... }
  ```

### Mutating State

As stated earlier, only ViewModels can change their `State` and it does so using its `setState` method.
For example:

```swift
yourViewModel.setState { (currentState: inout YourState) -> Void in
    ... your mutation logic here ...
}
```

The code inside the closure is executed in a background thread asynchronously.

### Subscribing to State

There are two ways to subscribe to `State` changes:
* The `invalidate` method via `CyanicViewController` and `ComponentViewController`
  * called when any of their `viewModel`(s)' `State` changes.
    
    For example:
    
    ```swift
    override func invalidate() {
        withState(yourViewModel) { (currentState: YourState) -> Void in
            ... your logic here ...
        }
    }
    ```
* ViewModel's `selectSubscribe` method overloads and `asyncSubscribe` method
  * called what the properties specified by the KeyPath(s) change to a **different** value
  
    NOTE: we recommend using type annotations here due to the fact that the compiler may not be able to infer types.

    ```swift
    // Not so verbose
    yourViewModel.selectSubscribe(to: \YourState.foo) { (foo: String) -> Void in 
        ... your logic here ...
    }

    // Verbose
    yourViewModel.selectSubscribe(
        to: \YourState.foo, 
        onNewValue: { (foo: String) -> Void in 
            ... your logic here ...
        }
    )

    // Two properties
    yourViewModel.selectSubscribe(
        keyPath1: \YourState.foo,
        keyPath2: \YourState.bar,
        onNewValue: { // will be called if both properties / either property change
            ... your logic here ...
        }
    )

    // Three properties
    yourViewModel.selectSubscribe(
        keyPath1: \YourState.foo,
        keyPath2: \YourState.bar,
        keyPath3: \YourState.baz,
        onNewValue: { // will be called if any of the properties change
            ... your logic here ...
        }
    )

    // Subscribing to an Async property
    yourViewModel.asyncSubscribe(
        to: \YourState.asyncProperty,
        onSuccess: {
            ... your logic here if successful ...
        },
        onFailure: {
            ... you logic here if failed ...
        }
    )
    ```

## CyanicViewController

CyanicViewController is the base class for UIViewControllers that wish to use the Rx functionality of the framework. We tried to be as flexible as possible and the only method with custom logic is viewDidLoad where we set up the RxSwift functionality for you. The core functionality of CyanicViewController is its `invalidate` method.

This method is called every time any of the CyanicViewController's viewModels change and it's called on the main thread asynchronously.

A very basic example:
```swift
class YourVC: CyanicViewController {
    ... other things ...

    override var viewModels: [AnyViewModel] { // any viewModels here will have their state observed by YourVC.
        return [
            yourViewModel.asAnyViewModel,
            yourOtherViewModel.asAnyViewModel
        ]
    }

    override func invalidate() {
        // This is called in the main thread asynchronously
        withState(yourViewModel, yourOtherViewModel) { // Call this method if you want to read the States.
            ... your logic here for state changes ...
        }
    }

}
```

**NOTE:** invalidate is called once when the CyanicViewController's viewDidLoad is called then after that, on every State change.