# Getting Started

### Installation

Cyanic is available via Cocoapods, simply add the following lines to your `Podfile`:

```
pod 'Cyanic'
pod 'LayoutKit', :git => 'https://github.com/hooliooo/LayoutKit.git'
```

### Why we use a forked version of LayoutKit

LayoutKit is the library that is responsible for most of the UI logic in Cyanic. However, as of April 17, 2019, there are some limitations to the current LayoutKit version in Cocoapods:

It is not updated to use Swift 5
Cyanic needs access to an internal initializer of the Layouts that allows you to declare the UIView subclass type as an argument.
Without these changes, Cyanic will continue to use the forked version.

### Setting up Sourcery

To access the code generation functionality of Cyanic. Create a `.sourcery.yml` file with the following parameters:

```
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
  "isFramework": false
```

This will allow Sourcery to figure out which files to read when you run `path/to/your/Pods/Sourcery/bin/sourcery`