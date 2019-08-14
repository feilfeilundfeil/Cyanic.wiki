## State

`State` objects represent the state of the screen, therefore it should contain properties that are related to the screen's content. In order to enforce value semantics and to make mutations explicit, we recommend that only `struct` entities adopt the `State` protocol. 

### Example

Lets say you have a login screen where you do some validation on the username and password.

Your LoginState definition could look something like:

```swift
struct LoginState: State {
    
    /**
     This static property represents some sort of initial state. For example, in this context, when a 
     user navigates to the login screen, both username and password are initially blank.
    */
    static var `default`: LoginState {
        return LoginState(username: "", password: "")
    }
    
    /**
     The string the user enters in the username textfield.
    */
    var username: String

    /**
     The string the user enters in the password textfield.
    */
    var password: String
}
```

The static var `default` defines a default instance of the LoginState. Typically used as the initial value of State.

Properties of the State object must conform to Hashable.



## ViewModel 

A ViewModel is an object that manages a single State object. It should contain methods that mutate its State in response to events such as a networking request or user input.

Expanding on the login screen example, your ViewModel could look something like this:

```swift
class LoginViewModel: ViewModel<LoginState> {
    
    /**
     This will change the username property of the LoginState instance owned by this ViewModel
    */
    func setUsername(_ text: String) {
        self.setState { $0.username = text }
    }

    /**
     This will change the password property of the LoginState instance owned by this ViewModel
    */
    func setPassword(_ text: String) {
        self.setState { $0.password = text }
    }
}

```

### Accessing State

There are two ways to access a ViewModel's `State`:
* ViewModel's `withState` method
  A ViewModel's state can be accessed via its `withState` method:
  ```swift
  loginViewModel.withState { (state: LoginState) -> Void in
      ... your logic here ...
  }
  ```

  Identical to [MvRx](https://github.com/airbnb/MvRx/wiki#accessing-state), the `ViewModel`'s `withState` method   is run asynchronously in a background thread where all pending `setState` closures are executed before any `withState` closures are run to ensure your reads have the latest instance of `State`

  For example:
  ```swift
  // state.username == "Cyanic"

  loginViewModel.withState { (state: LoginState) -> Void in
      print(state.username) 
  }

  loginViewModel.setState { (state: inout LoginState) -> Void in
      state.username = "Blue"
  }

  loginViewModel.withState { (state: LoginState) -> Void in
      print(state.username)
  }
  // "Blue"
  // "Blue"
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
        postInitialValue: false,
        onNewValue: { (foo: String) -> Void in 
            ... your logic here ...
        }
    )

    // Two properties
    yourViewModel.selectSubscribe(
        keyPath1: \YourState.foo,
        keyPath2: \YourState.bar,
        postInitialValue: false,
        onNewValue: { // will be called if both properties / either property change
            ... your logic here ...
        }
    )

    // Three properties
    yourViewModel.selectSubscribe(
        keyPath1: \YourState.foo,
        keyPath2: \YourState.bar,
        keyPath3: \YourState.baz,
        postInitialValue: false,
        onNewValue: { // will be called if any of the properties change
            ... your logic here ...
        }
    )

    // Subscribing to an Async property
    yourViewModel.asyncSubscribe(
        to: \YourState.asyncProperty,
        postInitialValue: false,
        onSuccess: {
            ... your logic here if successful ...
        },
        onFailure: {
            ... you logic here if failed ...
        }
    )
    ```

## Async<T: Hashable>

Cyanic can model asynchronous concepts such as a network request or an operation that hasn't finished execucting in the form of the `Async` enum.

It contains the following cases:
* Unintialized
* Loading
* Success
  * The Success case contains an associated value which is the successful result of the asynchronous operation
* Failure
  * The Failure case contains a CyanicError that contains a property called `errorDescription` which contains information about the failure

## Threading in Cyanic

Cyanic aims to make multithreading as easy to work with as possible and removes a lot of non UIKit logic away from the main thread as much as possible and executes work in a background thread. Accessing and mutating the ViewModel's state is thread safe. With that said, using Cyanic has a few caveats:

### Accessing State

```swift
withState(of: viewModel) { (state: LoginState) -> Void in
    ... your logic here ...
}
```

The global `withState(of:)` method accesses the State object in a synchronous manner and in the current thread. The State object accessed this way is immutable and will not change within the closure. But other `withState(of:)` calls may have different State objects if the State was changed.

```swift
viewModel.withState { (state: LoginState) -> Void in
    ... your logic here ...
}
```

The ViewModel's `withState` method will execute after all pending `setState` closures are resolved, which means the State will be the latest version at that point in the logic. 

### Mutating State

```swift
viewModel.setState { (state: inout LoginState) -> Void in
    ... your logic here ...
}
```

When you call `setState` the closure is passed to a background queue where it is resolved with other `setState` closures. After resolving all `setState` closures, a new State value is emitted if the State changed.

Your setState must be a pure function meaning when run multiple times it should yield the same result.

When the isDebugMode is enabled, setState will run the closure twice to make sure it the State objects are the same.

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