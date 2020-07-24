## 1 Introduction

Coding style is not an only aesthetic issue, but it is also a great way to boost productivity, code readability, and potentially significantly reduce false interpretation of code.

## 2 Structures

### 2.1 Project structure

Considering Salesforce not having acceptable source tracking mechanisms within itself, all the files are stored in bulk in type-specific folder structure:

![Project structure from VS code screenshot](https://github.com/Ihor-Horchynskyi/salesforce-code-style/blob/master/folder.png)

> Screenshot 2.1.1 Standard project structure of the source code

When working in scratch orgs it is possible to create your own folder structure within existing ones, grouping our feature-specific classes in folders. But you should be aware of the fact that deploying such code to sandbox or production will eventually save all the files in plain standard bulk type-specific folders as on screenshot 2.1.1


### 2.2 Init Order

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

## 3. Formatting

### 3.1 Braces

3.1.1 Braces usage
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

3.1.2 Empty blocks: may be concise

An empty block or block-like construct may be in __K & R style__. Alternatively, it may be closed immediately after it is opened, with no characters or line break in between (`{}`), __unless__ it is part of a _multi-block statement_ (one that directly contains multiple blocks: `if/else` or `try/catch/finally`).

Examples:

```
  // This is acceptable
  void doNothing() {}

  // This is equally acceptable
  void doNothingElse() {
  }

  // This is not acceptable: No concise empty blocks in a multi-block statement
  try {
    doSomething();
  } catch (Exception e) {}
```

### 3.2 Block indentation: 

Each time a new block or block-like construct is opened, the indent increases by __2 spaces__ or __1 tab__. "Tab"s are more universal in a way that you can customize values of your tab indentation in your IDE.
When the block ends, the indent returns to the previous indent level. The indent level applies to both code and comments throughout the block. 

### 3.3 One statement per line

Each statement is followed by a line break.

### 3.4 Column limit: 150

Your single line code length should not exceed 150 symbols. Any line that would exceed this limit must be line-wrapped.
> But this rule may have exceptions like lines where obeying the column limit is not possible i.e. a long URL.

### 3.5 Line-wrapping

There is no comprehensive, deterministic formula showing exactly how to line-wrap in every situation. Very often there are several valid ways to line-wrap the same piece of code.

3.5.1 Where to break

The prime directive of line-wrapping is: prefer to break at a __higher syntactic level__. Also:

1) When a line is broken at a non-assignment operator the break comes before the symbol. (Note that this is not the same practice used in Google style for other languages, such as C++ and JavaScript.)
2) This also applies to the following "operator-like" symbols:
    - the dot separator (`.`);
    - a pipe in a catch block (`catch (FooException | BarException e)`);
3) When a line is broken at an assignment operator the break typically comes after the symbol, but either way is acceptable.
    - This also applies to the "assignment-operator-like" colon in an enhanced `for` ("foreach") statement.
4) A method or constructor name stays attached to the open parenthesis (`(`) that follows it.
5) A comma (`,`) stays attached to the token that precedes it.
6) A line is never broken adjacent to the arrow in a lambda, except that a break may come immediately after the arrow if the body of the lambda consists of a single unbraced expression.

> Note: The primary goal for line wrapping is to have clear code, not necessarily code that fits in the smallest number of lines.

3.5.2 Indent continuation lines at least +4 spaces (+2 tabs)

When line-wrapping, each line after the first (each continuation line) is indented at least +4 from the original line.

When there are multiple continuation lines, an indentation may be varied beyond +4 as desired. In general, two continuation lines use the same indentation level if and only if they begin with syntactically parallel elements.

### 3.6 Whitespace

3.6.1 Vertical Whitespace

A single blank line always appears:

1. Between consecutive members or initializers of a class: fields, constructors, methods, nested classes, static initializers, and instance initializers.
Exception: A blank line between two consecutive fields (having no other code between them) is optional. Such blank lines are used as needed to create logical groupings of fields.

2. As required by other sections of this document.

3. A single blank line may also appear anywhere it improves readability, for example between statements to organize the code into logical subsections. A blank line before the first member or initializer, or after the last member or initializer of the class, is neither encouraged nor discouraged.

_Multiple_ consecutive blank lines are permitted, but never required (or encouraged).

3.6.2 Horizontal whitespace
Beyond where required by the language or other style rules, and apart from literals, comments and Javadoc, a single ASCII space also appears in the following places __only__.

1) Separating any reserved word, such as `if`, for or `catch`, from an open parenthesis (`(`) that follows it on that line
2) Separating any reserved word, such as `else` or `catch`, from a closing curly brace (`}`) that precedes it on that line
3) Before any open curly brace (`{`), with two exceptions:
         * `@SomeAnnotation({a, b})` (no space is used);
         * `String[][] x = {{"foo"}};` (no space is required between `{{`, by item 8 below);
    * On both sides of any binary or ternary operator. This also applies to the following "operator-like" symbols:  
         * the pipe for a catch block that handles multiple exceptions: `catch (FooException | BarException e)`;
         * the colon (`:`) in an enhanced `for` ("foreach") statement;
         * the arrow in a lambda expression: `(String str) -> str.length()`;
    * but not  
         * the dot separator (`.`), which is written like `object.toString()`
5) After `,:;` or the closing parenthesis (`)`) of a cast
6) On both sides of the double slash (`//`) that begins an end-of-line comment. Here, multiple spaces are allowed, but not required.
7) Between the type and variable of a declaration: `List<String>` list
8) Optional just inside both braces of an array initializer
    - `new int[] {5, 6}` and `new int[] { 5, 6 }` are both valid

This rule is never interpreted as requiring or forbidding additional space at the start or end of a line; it addresses only interior space.

### 3.7 Grouping parentheses: recommended
Optional grouping parentheses are omitted only when author and reviewer agree that there is no reasonable chance the code will be misinterpreted without them, nor would they have made the code easier to read. It is not reasonable to assume that every reader has the entire Java operator precedence table memorized.

## 4 Naming

### 4.1 Rules common to all identifiers

Identifiers use only ASCII letters and digits, and, in a small number of cases noted below, underscores. Thus each valid identifier name is matched by the regular expression `\w+`.

In Google Style, special prefixes or suffixes are not used. For example, these names are not Google Style: `name_`, `mName`, `s_name` and `kName`.

### 4.2 Class names 

Class names are written in __UpperCamelCase__.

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

### 4.2 Method names 

Method names are written in __lowerCamelCase__.

Method names are typically verbs or verb phrases. For example, `sendMessage` or `stop`.

### 4.3 sObjectNames

It is advised to write `sObject` API names and its fields' API names with __UpperCamelCase__.

### 4.4 Constant names 

Constant names use CONSTANT_CASE: all uppercase letters, with each word separated from the next by a single underscore.

```
static String nonFinal = "non-final";
static String FINAL_VARIABLE = "final";
```

### 4.5 Other names 

Parameter names, Local variable names are written in __lowerCamelCase__.

## 5 Camel case

Camel case should be used in a following way:

1) Convert the phrase to plain ASCII and remove any apostrophes. For example, "Müller's algorithm" might become "Muellers algorithm".
2) Divide this result into words, splitting on spaces and any remaining punctuation (typically hyphens).
    - Recommended: if any word already has a conventional camel-case appearance in common usage, split this into its constituent parts (e.g., "AdWords" becomes "ad words"). Note that a word such as "iOS" is not really in camel case per se; it defies any convention, so this recommendation does not apply.
3) Now lowercase everything (including acronyms), then uppercase only the first character of:
    - ... each word, to yield upper camel case, or
    - ... each word except the first, to yield lower camel case
4) Finally, join all the words into a single identifier.

Note that the casing of the original words is almost entirely disregarded. Examples:

| Prose form  | Correct | Incorrect |
| --- | --- | --- |
| "XML HTTP request"  | `XmlHttpRequest`  | `XMLHTTPRequest` |
| "new customer ID"  | `newCustomerId`  | `newCustomerID` |
| "inner stopwatch"  | `innerStopwatch`  | `innerStopWatch` |
| "supports IPv6 on iOS?"  | `supportsIpv6OnIos`  | `supportsIPv6OnIOS` |
| "YouTube importer"  | `YouTubeImporter` OR `YoutubeImporter`  | |

## 6 Programming Practices

### 6.1 Caught exceptions: not ignored

Except as noted below, it is very rarely correct to do nothing in response to a caught exception. (Typical responses are to log it, or if it is considered "impossible", rethrow it as a _custom error_.)

When it truly is appropriate to take no action whatsoever in a catch block, the reason this is justified is explained in a comment.

```
try {
  Integer i = Integer.valueOf(response);
  return handleNumericResponse(i);
} catch (TypeException ok) {
  // it's not numeric; that's fine, just continue
}
return handleTextResponse(response);
```

## 7 Javadoc

As it is said: "Well written code can introduce itself better than any documentation describing it". Even though, sometimes it is a great way to reduce studying codebase for newbies or even for future yourself explaining what was going on in this project. 

A brief and clear explanation of complex logic is a good practice.

Also, as another benefit, when using VS Code, it provides you method, parameters and return type description when using hotkeys or auto-filling which is great.

### 7.1 Formatting

7.1.1 General form

The basic formatting of Javadoc blocks is as seen in this example:

```
/**
 * Multiple lines of Javadoc text are written here,
 * wrapped normally...
 */
  public int method(String p1) { ... }
```

... or in this single-line example:

```
/** An especially short bit of Javadoc. */
```

The basic form is always acceptable. The single-line form may be substituted when the entirety of the Javadoc block (including comment markers) can fit on a single line. Note that this only applies when there are no block tags such as @return.

7.1.2 Paragraphs
One blank line—that is, a line containing only the aligned leading asterisk (`*`)—appears between paragraphs, and before the group of block tags if present. Each paragraph but the first has <p> immediately before the first word, with no space after.

7.1.3 Block tags
Any of the standard "block tags" that are used appear in the order `@param`, `@return`, `@throws`, `@deprecated`, and these four types never appear with an empty description. When a block tag doesn't fit on a single line, continuation lines are indented four (or more) spaces from the position of the `@`.

### 7.2 The summary fragment
Each Javadoc block begins with a brief __summary fragment__. This fragment is very important: it is the only part of the text that appears in certain contexts such as class and method indexes.

This is a fragment—a noun phrase or verb phrase, not a complete sentence. It does not begin with A {@code Foo} is a..., or This method returns..., nor does it form a complete imperative sentence like Save the record.. However, the fragment is capitalized and punctuated as if it were a complete sentence.

> Tip: A common mistake is to write simple Javadoc in the form /** @return the customer ID */. This is incorrect, and should be changed to /** Returns the customer ID. */.
