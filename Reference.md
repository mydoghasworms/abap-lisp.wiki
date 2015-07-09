#ABAP Lisp Reference

_Warning! This is part reference and part spec. Don't expect anything to work 100% as you read it here. This software is still in its very early stages. Things will change, too._

## Syntax

The ABAP Lisp interpreter utilizes elements of both Scheme and Common Lisp, but should not be understood to be an implementation of either.

For example, the way truth is represented in ABAP Lisp follows more closely the Common Lisp interpretation, i.e. there is no `false` (#f) symbol. Instead, false is represented by `nil`. All other values, include `true` are taken to mean the opposite of `nil`.

Input to the interpreter consists of a series of expressions (which can be nested). The basic input consists of symbols, numbers and strings, which can be ordered and combined in lists, which are demarcated by parentheses.

As in all Lisps, function calls consist of a list where the first symbol is evaluated to a function, and consecutive elements are taken as the arguments to which the function is applied. To prevent a list from being evaluated, it can be quoted (see below).

The following is an example of valid ABAP Lisp:

    (define a 20)
    (define (add-to-a x) (+ a x))
    (add-to-a 100) -> 120

### Comments

Not supported yet. To be implemented with [Issue 3](../issues/3).

### Syntactic Shortcuts

The only special syntactic form at present is the `quote` shortcut, which is represented by a single quote `'` in front of an element. So putting `'` in front of a list, causes the list to be returned without evaluating it as a function application:

    '(a b c)

## Types

The basic element in the ABAP Lisp environment is referred to hereafter as an element or `Element`. This can be anything: A number, symbol, cell list etc. Other types of elements are specializations of the element. Specifically, the following element types are currently defined in the interpreter:

Element Type | Description | Examples
---|---|---
Symbol | Alphanumeric name | aardvark
Number | Any number | 20, -5, 1.9232E4
String | A String | "The friendly dog"
Cell   | An element of a List | ( 1 )*
Lambda | A function | (lambda (n) (+ n 1))
Native | A built-in function | `cons`, `length` etc.
Hash   | Key-value map for fast look-ups | 

There are more types relating to integration with ABAP, which are described further on.

_* You cannot really see a cell; it is the item that holds a reference to an element and the next item in the list._

## Built-in functions

The following is a list of first-class built-in procedures, meaning they can be passed as arguments or returned from functions.

### Basic Functions

Function | Result | Description | Inputs
---|---|---|---
`+, -, *, /` | Number | Mathematical operators | List of numbers
`<, <=, >, >=, =` | `true` or `nil` | Comparison operators | List of numbers
`append` | Combined List | Appends second argument to first | List and another element (preferably another list)
`list` | List | Creates a list of all arguments | 1-n elements
`length` | Number | Gives the length of a list | A list
`car` | Element | Returns the first element in a list | A List
`cdr` | List or `nil` | Returns the list after the first element or `nil` | A list
`cons` | List | Constructs a new list, making the first element the head and the second input (usually a list) the tail (like prepending, almost) | Two elements (preferably the second should be a list)
`nil?` | `true` or `nil` | Tests if the input is `nil` | An element
`null?` | `true` or `nil` | An alias for `nil?` added for compatibility with Scheme-based tests | An element
`equal?` | `true` or `nil` | Tests if the given arguments are equal (either by symbol or number) or, in the case of a list, whether it is the same list | Two elements

The following functions are special symbols understood by the interpreter, but not defined as first-class functions. In other words, they cannot be passed as arguments or returned by functions.

Function | Result | Description | Inputs
---|---|---|---
`quote` | Element | Returns the argument verbatim, without evaluating it | An element
`if` | Element or `nil` | Evaluates the first argument. If true, the second argument is evaluated. If not, a third argument is evaluated, otherwise nil (false) is returned | Two elements (test and result) and optional third argument for else
`define` | Symbol | Assigns a value to a symbol | Symbol or List and an Element
`lambda` | Lambda | Defines an anonymous function; first input is a list of formal parameters; second is the body to be evaluated | List and 1-n Elements
`begin` | Element | Evaluates all arguments as expressions in turn; a nice way to string a lot of expressions together to be executed | 1-n Elements

### Hash-related functions

Function | Result | Description | Inputs
---|---|---|---
`make-hash` | Hash | Create hash from list of alternating key/value pairs | List
`hash-keys` | List | Returns keys of hash as list of symbols | Hash
`hash-get` | Element or `nil` | Returns entry of hash by key or `nil` if key not in table | Hash, Element (key)
`hash-insert` | nil | Insert an entry by key | Hash, Element (key), Element (value)
`hash-remove` | nil | Remove an entry by key | Hash, Element (key)

**Example:**

```scheme
(define h1 (make-hash '(dog "bow-wow" cat "meow" kennel (dog cat hedgehog))))
h1                                  ;; -> <Hash>
(hash-keys h1)                      ;; -> ( dog cat kennel )
(hash-get h1 'kennel)               ;; -> ( dog cat hedgehog )
(hash-remove h1 'kennel)            ;; -> nil
(hash-get h1 'sparrow)              ;; -> nil
(hash-insert h1 'sparrow "whoosh")  ;; -> nil
(hash-get h1 'sparrow)              ;; -> whoosh
(hash-keys h1)                      ;; -> ( dog cat sparrow )
```

### ABAP-integration functions

The following functions

**TBC...**