### Methods

When defining a branch in a choice file, normally you can return a specific value that can be used in some way. On top of this, or in place of this, you can indicate that you want a method to be called which is done like so.

`-> "method choice" ~ #method;`

The `#` is used to indicate a method along with the full name of the method as it appears in whatever language is interpreting the file. Parameters can be given as normal if needed: `#method(param1, param2)`.

When returning values _and_ calling a method within the same branch, the keyword `-then->` is required, and the returned values should go first.

`-> "method choice" ~ ["string", 1] -then-> #method;`

Multiple methods can be called by separating each call with commas.

`-> "method choice" ~ ["string", 1] -then-> #method1(param1), #method2, #method3(param1, param2);`

> Methods may need to be referenced somewhere within the codebase that interprets the file; some form of registry that calls a method on a specific object. This shouldn't be done flexibly, but used for objects that you know are going to exist at all times, for example a `Player` object in a game or a `Window` in some kind of UI application.

---

### Variables

As an extension of referencing methods, variables can also be referenced with `#:`. If the variable is an object that has a method that returns a value, a `.` can be used to specify that method. 

```
-if(#:alive)-> {
  -> "someChoice", "Some choice" ~ 2;
};
-if(#:player.isAlive)-> {
  -> "someOtherChoice", "Some other choice" ~ 3;
};
```

> These variables should be referenced using a getter, similar to a method would be.