# Salesforce coding style guide

## 1. Introduction

Coding style is not an only aesthetic issue, but it is also a great way to boost productivity, code readability, and potentially significantly reduce false interpretation of code.

## 2. Source file basics 

### 2.1 Class Naming

Class files should be named with camelCase with the first letter being capital.

It is advised to group your code with feature-specific prefixes/namespaces, to keep related classes close to each other where this is reasonable.
Adding feature specific prefix at the beginning of the class name significantly improves further code structure readability.

It is also advisable to add postfix to a class name when a class implements specific behavior i.e. __Queuable__, __Batches__, or being a __controller__ for UI pages.

Example:

```
JiraService.cls
JiraServiceTest.cls
JiraCustomerRequestQueuable.cls
InvoiceTriggerHandler.cls
InvoiceTriggerHandlerTest.cls
```

### 2.2 Documentation

As it is said: "Well written code can introduce itself better than any documentation describing it". Even though, sometimes it is a great way to reduce studying codebase for newbies or even for future yourself explaining what was going on in this project. 

A brief and clear explanation of complex logic is a good practice.

Also, as another benefit, when using VS Code, it provides you method, parameters and return type description when using hotkeys or auto-filling which is great.

## 3 Source file structure

### 3.1 Project structure

Considering Salesforce not having acceptable source tracking mechanisms within itself, all the files are store classified by their types and stored in bulk in type-specific folder structure:

![Project structure from VS code screenshot](https://github.com/Ihor-Horchynskyi/salesforce-code-style/blob/master/folder.png)

> Screenshot 3.3. Standard project structure of the source code

When working in scratch orgs it is possible to create your own folder structure within existing ones, grouping our feature-specific classes in folders. But you should be aware of the fact that deploying such code to sandbox or production will eventually save all the files in plain standard bulk type-specific folders as on screenshot 3.1.


### 3.2 Init Order

Declaring your class you should follow those sequence:

```
1) Static variables;
2) Non-static variables;
3) Static init blocks;
4) Non-static init blocks;
5) No argument constructor;
6) constructors with arguments;
7) Non-static methods;
8) Static methods;
9) Inner classes;
10) Custom exceptions;
```

Initializing variables in the method body should happen as close to the code logic that uses it as close as reasonably possible.

This order is not the only acceptable. 
> "What is important is that each class uses some logical order, which its maintainer could explain if asked. For example, new methods are not just habitually added to the end of the class, as that would yield "chronological by date added" ordering, which is not a logical ordering." - [Google Java Style Guide](https://google.github.io/styleguide/javaguide.html).

## 4. Formatting

### 4.1 Braces

Braces are used with `if`, `else`, `for` and `while` statements, even when the body is empty or contains only a single statement.

Braces follow the __Kernighan and Ritchie style__ ("Egyptian brackets") for __nonempty__ blocks and __block-like__ constructs:

- No line break before the opening brace.
- Line break after the opening brace.
- Line break before the closing brace.
- Line break after the closing brace, _only_ if that brace terminates a statement or terminates the body of a method, constructor, or _named_ class. For example, there is _no_ line break after the brace if it is followed by _else_ or a _comma_.

Examples:

```
return () -> {
  while (condition()) {
    method();
  }
};

return new MyClass() {
  public void method() {
    if (condition()) {
      try {
        something();
      } catch (Exception) {
        recover();
      }
    } else if (otherCondition()) {
      somethingElse();
    } else {
      lastThing();
    }
  }
};
```

