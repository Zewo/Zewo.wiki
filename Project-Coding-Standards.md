> This document is a stub and needs to be written in full.

# Overview

It is important to ensure a consistent development style across Zewo and it's many sub-projects. When consumers of these libraries use any part or the project in whole they should have a sense that the entire project was written by one person "Zewo" so that patterns of use and implementation can be assumed. This reduces the effort involved in applying Zewo and it's parts to their own projects.

## Minor Syntax Details

### Colon Placement
Attach colons to the variable they describe: 

##### Use
```swift
var connection: Connection
``` 
##### Instead of
```swift
var connection : Connection
```

### New lines at the end of files

Ensure you leave a trailing newline at the end of every file

### Hanging Comma in the dependencies list

##### Use
```swift
dependencies: [
    .Package(url: "https://github.com/Zewo/Data.git", majorVersion: 0, minor: 4),
]
``` 
##### Instead of
```swift
dependencies: [
    .Package(url: "https://github.com/Zewo/Data.git", majorVersion: 0, minor: 4)
]
```

### Type inference where possible

Let the compiler do the work for you! It doesn't hurt readability.

##### Use
```swift
struct Thing {
    let id = 10
}
```

##### Instead of
```swift
struct Thing {
    let id: Int = 10
}
```

##### Unless

If the properties are optional, then you have to be explicit about it.
```swift
struct Thing {
    let id: Int? = 10
}
```

## Patterns

### Use value types unless reference semantics are necessary or make more sense

Strive to use `struct` as much as possible. This makes your code safer and faster. If you do need reference semantics, it is fine to use `final class`.

### Use the `final` keyword for classes unless inheritance makes more sense (it rarely does)

In Zewo (and Swift in general), composition is heavily preferred over inheritance. If you feel like inheritance makes more sense in your case, consult your fellow contributors before committing to it.

### Use `let` by default, and change to `var` if mutating is necessary

Immutability is a good pattern which reduces state in your code, often making it safer and easier to follow. However, don't hesitate to make a variable mutable if it makes sense.