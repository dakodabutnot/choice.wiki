This section talks about referencing specific data and functionality within the codebase that is interpreting the Choice file. Both methods and variables can be referenced, but they should ideally be done inflexibly and only so that the methods can be called or the variables can be accessed at _any time_. Methods should complete their functionality on objects that will _definitely_, and preferably _always_, exist.

### Methods

When defining a branch in a choice file, normally you can return a specific value that can be used in some way. On top of this, or in place of this, you can indicate that you want a method to be called which is done like so.

`-> "method choice" ~ #method;`

The `#` is used to indicate a method along with the full name of the method as it appears in whatever language is interpreting the file. Parameters can be given as normal if needed: `#method(param1, param2)`.

When returning values _and_ calling a method within the same branch, the keyword `-then->` is required, and the returned values should go first.

`-> "method choice" ~ ["string", 1] -then-> #method;`

Multiple methods can be called by separating each call with commas.

`-> "method choice" ~ ["string", 1] -then-> #method1(param1), #method2, #method3(param1, param2);`

---

### Variables

As an extension of referencing methods, variables can also be referenced with `#:`.

`-> "someChoice", "Some choice" ~ #:someValue;`

The above snippet would return a variable registered with the interpreter _to_ the interpreter, although I don't know why you'd want to do that but I guess the option's there.