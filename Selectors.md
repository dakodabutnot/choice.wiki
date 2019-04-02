Sometimes you might want to make a branch of your structure only accessible when a specific condition is met, and you can use selectors to do that: 'If's and Switches. These work the same as they would in any other language, however with some limitations.

### If

The syntax for an If statement is like so:

```
-if(condition)-> {
  // branches become accessible
  -> "choice" ~ [1, "two"];
};
```

An optional `else` branch is also available.

```
-if(condition)-> {
  // branches become accessible
  -> "choice" ~ [1, "one"];
}-else-> {
  // some other branches become accessible
  -> "choice-2" ~ [2, "two"];
};
```

The limitation of this statement is that the boolean expressions that are evaluated should be kept as simple as possible. A single boolean variable reference or an equation is fine (`#:playerLevel > 5`, see [references](https://github.com/dakodabutnot/choice/wiki/Referencing#variables) for more information), but not massive equations that need to be resolved. That logic is better kept within the codebase.

### Switch

The syntax for a Switch statement is like so:

```
-switch(variable)-> {
  case1 -> "choice-1" ~ [1];
  case2 -> "choice-2" ~ [2];
// e.g. - let's assume 'variable' is a String value
// if its value is "admin", let's display an extra branch
  "admin" -> "admin-choice" ~ #adminPanel;
};
```

> See [referencing methods](https://github.com/dakodabutnot/choice/wiki/Referencing#methods) for information on the use of `#adminPanel` in this example.

> At the moment I'm currently thinking that the Switch should only support enumerated types since I am writing the interpreter in Java, however that will change for other languages.