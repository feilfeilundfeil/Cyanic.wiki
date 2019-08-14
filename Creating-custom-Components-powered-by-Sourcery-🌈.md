## Setting up your project for Cyanic

In order to connect your project with the Sourcery 🌈 dependency of Cyanic, you must first create a .sourcery.yml file and add the following configuration:
   ```yml
   sources:
     - Pods/Cyanic/Sources/Protocols
   templates:
     - Pods/Cyanic/Templates
   output:
     path: PATH/TO/YOUR_OUTPUT_DIRECTORY
     link: PATH/TO/YOUR_XCODEPROJ
     target: NAME_OF_YOUR_TARGET
     group: NAME_THE_GROUP_WHERE_YOU_WANT_YOUR_GENERATED_FILES
   args:
     "project": "YOUR_PROJECT_NAME"
   ```

With this configuration, you will now have access to Cyanic's predefined templates and defined annotations in the framework. Whenever you run `$PODS_ROOT/Sourcery/bin/sourcery`, the created directory will contain the generated files.
## Creating Custom Components

When creating a custom Component, we use the following procedure:
1. Define a `protocol` containing the custom properties and annotations
2. Create a `struct` that adopts the protocol
3. Create a ComponentLayout subclass
3. Run `$PODS_ROOT/Sourcery/bin/sourcery`

## A detailed example

The `Component` annotation is the name of the struct that will adopt this protocol. Used by Sourcery.

The `AutoEquatableComponent` and `AutoHashableComponent` annotations will tell Sourcery to generate the Equatable and Hashable implementations for CustomSpacingComponent

```swift
// sourcery: AutoEquatableComponent,AutoHashableComponent 
// sourcery: Component = CustomSpacingComponent
protocol CustomSpacingComponentType: Component {
    
    // sourcery: defaultValue = "44.0"
    var height: CGFloat { get set }

    // sourcery: defaultValue = UIColor.green
    var backgroundColor: UIColor { get set }
}
```

The `AutoGenerateComponent` annotation tells Sourcery to generate the properties of this struct inline.

The `AutoGenerateComponentExtension` annotation tells Sourcery to generate a factory method on `ComponentsController` that returns this struct

The `ComponentLayout` annotation tells Sourcery what the name of the `Component`'s `ComponentLayout` is.
```swift
// sourcery: AutoGenerateComponent,AutoGenerateComponentExtension
// sourcery: ComponentLayout = CustomSpacingComponentLayout
struct CustomSpacingComponent: CustomSpacingComponentType { // left intentionally empty 
}
```

The custom ComponentLayout
```swift
public final class CustomSpacingComponentLayout: SizeLayout<UIView>, ComponentLayout {

    public init(component: CustomSpacingComponent) {
        let size: CGSize = CGSize(width: component.width, height: component.height)
        super.init(
            minWidth: size.width,
            maxWidth: size.width,
            minHeight: size.height,
            maxHeight: size.height,
            alignment: Alignment.center,
            flexibility: Flexibility.inflexible,
            viewReuseId: CustomComponentLayout.identifier,
            sublayout: nil,
            config: { (view: UIView) -> Void in
                view.backgroundColor = component.backgroundColor
            }
        )
    }
}
```

Now when you run `$PODS_ROOT/Sourcery/bin/sourcery`, 

CustomSpacingComponent should have the following changes:

```swift
// sourcery: AutoGenerateComponent,AutoGenerateComponentExtension
// sourcery: ComponentLayout = CustomSpacingComponentLayout
struct CustomSpacingComponent: CustomSpacingComponentType {
// sourcery:inline:auto:CustomSpacingComponent.AutoGenerateComponent
    /**
     Work around Initializer because memberwise initializers are all or nothing
     - Parameters:
         - id: The unique identifier of the CustomSpacingComponent.
    */
    public init(id: String) {
        self.id = id
    }

    public var id: String

    public var width: CGFloat = 0.0

    public var height: CGFloat = 44.0

    public var backgroundColor: UIColor = UIColor.green

    // sourcery: skipHashing, skipEquality 
    public var layout: ComponentLayout { return CustomSpacingComponentLayout(component: self) }

    public var identity: CustomSpacingComponent { return self }
// sourcery:end
}
```

Your AutoEquatableComponent+YOUR_PROJECT_NAME.swift should contain:

```swift
... other stuff ...

// MARK: - CustomSpacingComponent AutoEquatableComponent
extension CustomSpacingComponent: Equatable {}
public func == (lhs: CustomSpacingComponent, rhs: CustomSpacingComponent) -> Bool {
    guard lhs.backgroundColor == rhs.backgroundColor else { return false }
    guard lhs.id == rhs.id else { return false }
    guard lhs.width == rhs.width else { return false }
    guard lhs.height == rhs.height else { return false }
    return true
}

... other stuff ...
```

Your AutoHashableComponent+YOUR_PROJECT_NAME.swift should contain:

```swift
... other stuff ...

// MARK: - CustomSpacingComponent AutoHashableComponent
extension CustomSpacingComponent: Hashable {
    public func hash(into hasher: inout Hasher) {
        self.backgroundColor.hash(into: &hasher)
        self.id.hash(into: &hasher)
        self.width.hash(into: &hasher)
        self.height.hash(into: &hasher)
    }
}

... other stuff ...
```

Your DataSourceControllers++YOUR_PROJECT_NAME.swift should contain:

```swift
public extension ComponentsController {
    ... other stuff ...
    /**
        Generates a CustomSpacingComponent instance and configures its properties with the given closure. You must provide a
        unique id in the configuration block, otherwise it will force a fatalError.
        - Parameters:
            - configuration: The closure that mutates the mutable CustomSpacingComponent.
            - mutableComponent: The StaticSpacingComponent instance to be mutated/configured.
        - Returns:
            CustomSpacingComponent
    */
    @discardableResult
    mutating func customSpacingComponent(configuration: (_ mutableComponent: inout CustomSpacingComponent) -> Void) -> CustomSpacingComponent {
        var mutableComponent: CustomSpacingComponent = CustomSpacingComponent(id: Constants.invalidID)
        configuration(&mutableComponent)
        mutableComponent.width = self.width
        guard ComponentStateValidator.hasValidIdentifier(mutableComponent)
            else { fatalError("You must have a unique identifier for this component") }
        self.add(mutableComponent)
        return mutableComponent
    }

    ... other stuff ...
}

public extension SectionController {
    ... other stuff ...

    /**
        Generates a CustomSpacingComponent instance and configures its properties with the given closure. You must provide a
        unique id in the configuration block, otherwise it will force a fatalError.
        - Parameters:
            - configuration: The closure that mutates the mutable CustomSpacingComponent.
            - mutableComponent: The CustomSpacingComponent instance to be mutated/configured.
        - Returns:
            CustomSpacingComponent
    */
    @discardableResult
    mutating func customSpacingComponent(configuration: (_ mutableComponent: inout CustomSpacingComponent) -> Void) -> CustomSpacingComponent {
        var mutableComponent: CustomSpacingComponent = CustomSpacingComponent(id: Constants.invalidID)
        configuration(&mutableComponent)
        mutableComponent.width = self.width
        guard ComponentStateValidator.hasValidIdentifier(mutableComponent)
            else { fatalError("You must have a unique identifier for this component") }
        self.sectionComponent = AnyComponent(mutableComponent)
        return mutableComponent
    }

    ... other stuff ...
}
```

With a little bit of set up, you've created the Equatable/Hashable implementations and customized the ComponentsController to use your custom Component! Nice! 🙌

## Cyanic-specific Sourcery annotations

Here are the annotations we use in our Sourcery templates.

* **isExcluded**: will be excluded out of the auto generation of properties from the AutoGenerateComponent template.
* **defaultValue**: specifies the defaultValue of the property for code generation via the AutoGenerateComponent template.
* **isWeak**: specifies that the property will be labeled weak for code generation via the AutoGenerateComponent template.
* **isLazy**: specifies that the property will be labeled lazy for code generation via the AutoGenerateComponent template.
* **isLayout**: specifies that the property is the ComponentLayout for code generation via the AutoGenerateComponent template.
* **Component**: specifies the type name of the Component whose properties will be Equatable and Hashable via the AutoEquatableComponent and AutoHashableComponent template.
* **ComponentLayout**: specifies the type name of the ComponentLayout that will be used by the Component
* **RequiredVariables**: specifies that the Component has additional required variables that must be mutabled to be considered valid. Used by the AutoGenerateComponentExtensions swifttemplate.
* **AutoGenerateComponent**: specifies that the custom Component will have generated properties via its custom ComponentType protocol
* **AutoEquatableComponent**: specifies that the custom Component will have a generated implementation of Equatable.
* **AutoHashableComponent**: specifies that the custom Component will have a generated implementation of Hashable.
* **AutoGenerateComponentExtension**: specifies that the custom Component will have a generated implementation of a factory method as an extension to ComponentsController.

For more examples, please look at our [built in components](https://github.com/feilfeilundfeil/Cyanic/tree/master/Sources/Components)

## Cyanic's Sourcery Templates 🌈

* [AutoEquatableComponent.stencil](https://bitbucket.org/FFUF/ffuf-ios-components/src/master/Templates/AutoEquatableComponent.stencil)

* [AutoHashableComponent.stencil](https://bitbucket.org/FFUF/ffuf-ios-components/src/master/Templates/AutoHashableComponent.stencil)

* [AutoGenerateComponent.stencil](https://bitbucket.org/FFUF/ffuf-ios-components/src/master/Templates/AutoGenerateComponent.stencil)

* [AutoGenerateComponentExtensions.swifttemplate](https://bitbucket.org/FFUF/ffuf-ios-components/src/master/Templates/AutoGenerateComponentExtensions.swifttemplate)