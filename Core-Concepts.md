## State

`State` is a protocol that should only be adopted by `struct` data structures to enforce value semantics and to make mutations explicit. The `ViewModel` is a generic class based on the `State` it is managing. **Only the ViewModel can mutate** the `State` it is managing.

`State` is initialized with the ViewModel, in fact, the initializer for a ViewModel is `init(initialState:)`

## ViewModel 

We understand that `ViewModel` in iOS is so generic, that it can mean a lot of things. But in Cyanic, `ViewModel` functions like a business logic controller. We decided to keep the name `ViewModel` so communication with our Android team is easier.

It executes/delegates business logic related to its screen and mutates its `State` accordingly.

### Accessing a ViewModel's State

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