# iOS Styleguide

The goal of this styleguide is to increase the consistency in our code. This will help people understand, review, and write code more easily. 
This is a living document, but changes should be discussed with the team before editing or amending.

- [Naming conventions](#naming-conventions)
  - Variables
  - Classes
  - Protocols
  - `guard let`
  - Shorthands
- [File structure](#file-structure)
  - Order of definition
  - Private functions
- [Constants](#constants)
- [Warning Comments](#warning-comments)

## Naming conventions

### Variables

We use `camelCase` for our variable names.

```swift
let productid: UUID // BAD
let product_id: UUID // BAD
let productId: UUID // GOOD
```

Boolean variables should always start with words like `is`, `has`, `should`, as this distinguishes 
them from other values, and reads naturally when used in if-statements.

```swift
let buttonIsEnabled: Bool // BAD
let isButtonEnabled: Bool // GOOD
```

For empty arrays and dictionaries, use type annotation. (For an array or dictionary assigned to a large, multi-line literal, use type annotation.)

```swift
// BAD
var users = [User]()
var headers = [String: String]()
// GOOD
var users: [User] = []
var headers: [String: String] = [:]
```

Always prefer lets over vars, and private over internal/public variables, in order not 
to expose objects and variables unnecessarily, and to keep the namespace clean. You can always change it when it's causing problems.

```swift
// BAD, since the variable will be internal by default, and thus exposed to the whole module
class MyViewModel {

  var myModel: MyModel // Even though the variable is never changed, it's denoted as a var

  init(myModel: MyModel) {
    self.myModel = myModel
  }

  func doSomething() {
    print(myModel.id)
  }
}
// GOOD, since the property is now screened off from other objects, and cannot be changed
class MyViewModel {

  private let myModel: MyModel

  init(myModel: MyModel) {
    self.myModel = myModel
  }

  func doSomething() {
    print(myModel.id)
  }
}
```

### Classes

Always be specific in your naming. Don't use abbreviations. 

```swift
// BAD
class PrdDetailsPresenter {

}
// GOOD
class ProductDetailsPresenter {

}
```

### Protocols

Protocol names should always consist of the class type it's describing, and end in the `-Protocol` suffix. 
This is so that our mocking framework Cuckoo can recognize which files to scan for protocols to mock.

```swift
// BAD
protocol NumberFormatting {
  // ...
}
// GOOD
protocol NumberFormatterProtocol {
  // ...
}
```
Below you can find a graph that can help you to decide if you need to create a protocol or not:

<img width="1256" alt="Screenshot 2022-08-18 at 15 17 53" src="https://user-images.githubusercontent.com/81751553/185406097-83dda925-f36f-4205-8a62-8d004cff3bf2.png">

### `guard let`

If you need to unwrap an optional value, prefer to use a `guard let` statement. Always give the unwrapped variable the same name as the optional variable. If the only thing you do in the `guard`'s body is return, then put that on the same line as the condition. For example:
```swift
var name: String?
// ...
guard let name = name else { return }
```
If you're in a closure where `self` could possible be de-initialized (e.g. `weak self`), then unwrap it into `self` (so not `strongSelf` or anything similar):
```swift
asyncFunction { [weak self] in
  guard let self = self else { return }
  // ...
}
```
This prevents accidental usage of `self?` later on in the code, as it will throw a compiler error.

## File structure

### Order of definition
Every object that has properties, initializers, and/or functions, should declare them in that order. You always start with properties, then declare initializer(s), and then declare the functions.

**Example:**
```swift
// BAD
class Product {

  private let id = UUID()
  
  func purchase() {
    // ...
  }
  
  private let price: Price
  
  func formatPrice() -> String {
    // ...
  }

  init() {}
}

// GOOD
class Product {

  private let id = UUID()
  private let price: Price
  
  init() {}
  
  func purchase() {
    // ...
  }
  
  func formatPrice() -> String {
    // ...
  }
}
```

### Private functions
Private functions of a class or struct should be defined in a private extension of that class (within the same file). We use ```MARK: - Private``` to mark the private section. Functions in a private extension don't need the ```private``` keyword in front of them.

**Example:**
```swift 
class MyCoolClass {

  init() {}

  func internalFunction1() { }

  func internalFunction2() { }

  func internalFunction3() { }
}


// MARK: - Private
private extension MyCoolClass {

  func privateFunction1() { }

  func privateFunction2() { }
}

```

## Constants

When defining a constants, you should do this in an `enum`. This is a lot cheaper than creating a class, and doesn't have the auto-generated unused intializer that using a struct would result in.

**Example:**
```swift
// GOOD
enum CommunityStrings {
  static let eventTitle: String = "Public Events"
}

// BAD: Will generate unused CommunityStrings.init() method
struct CommunityStrings {
  static let eventTitle: String = "Public Events"
}
```

## Warning comments

**`#warning`** is a keyword in Swift that you can use to flag areas of the code that require attention or improvement. When compiled, Xcode will display a warning with your message and the line number where the **`#warning`** comment is located. This helps draw attention to potential issues or areas that require further attention.

To use **`#warning`** in Swift, follow these steps:

1. Locate the line(s) of code that require attention or improvement.
2. Add a **`#warning`** comment above the line(s) of code.
3. Save your changes and recompile the code. Xcode will display a warning message in the Issue Navigator with your **`#warning`** message and the line number where the comment is located.
4. To learn how to create a snippet for developer warning. You can refer to the discussion on GitHub by following [this link](https://github.com/coolblue-development/cocoa-coolblue-shopping-app/discussions/5418).

It is important to use **`#warning`** comments judiciously to avoid leaving too many unfinished tasks behind. Instead, consider creating a Jira ticket with a description of the issue and possible solutions, as discussed earlier.

## Usage
```swift
#warning("Navigate to the storefront screen [MA-xxxxx]")
```

 - If you need to add a comment between modifiers in SwiftUI, you can use the **`TODO`** comment, which is sometimes necessary in edge cases.
 
 ## Usage TODO For Edge Case
```swift
var body: some View {
  Text(viewData.title)
    .heading2()
  // TODO: - Change this modifier after merging it to feature branch [MA-xxxxx].
    .foregroundColor(.yellow)
}
```

### Shorthands

A new shorthand syntax for unwrapping optionals using if let and guard let statements has been introduced with Swift 5.7. With this new syntax, we can now unwrap optionals into shadowed variables of the same name as the original optional. It comes with a few advantages:
- The code is easier to read
- Instead of using short variable names, the new shorthand allows descriptive variable names while maintaining readability.

So, it has been decided to make use of it and here is how to do so:

**Before Swift 5.7:**

```swift
let foo: String? = "optional string"

if let foo = foo { 
    // foo contains a value
}
```

**With the new shorthand syntax in Swift 5.7:**

```swift
let foo: String? = "optional string"

if let foo { // no longer need = foo 
    // foo contains a value
  }
```
