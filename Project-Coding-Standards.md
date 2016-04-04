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