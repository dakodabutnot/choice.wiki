Sometimes you might want to make a branch of your structure only accessible when a specific condition is met, and you can use selectors to do that: 'If's and Switches. These work the same as they would in any other language, however with some limitations.

### If

The syntax for an `if` statement is like so:

```
-if(condition)-> {
  // branches become accessible
  -> "choice" ~ [1, "two"];
};
```

If the `condition`, which is a boolean expression (or a method that returns one), evaluates to true, then the branches below will be returned from the statement.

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

The `else` branch is for when you want to return something different if the initial expression didn't evaluate to true.

Be careful when it comes to evaluating the boolean expressions here, since complicated logic is probably best kept within the codebase. You shouldn't really be using massive expressions full of boolean operators. If you want to do that, it makes much more sense to move that into a function in your codebase and give the method an appropriate name.

So instead of...

```
-if(#:playerLevel > 25 && #:playerClass == "Thief" && #:thisNPC.respect > 400)-> {
  ...
};
```

...you could maybe do...

```
-if(#validForFinalQuest())-> {
  ...
};
```

...which is a badly thought-out example but I hope you get the gist. I can honestly expect that I will probably ignore this advice myself, so go nuts.

You can probably also nest ifs within each other, which would be what you should do for when you really wanna do what I just advised you not to do above.

```
-if(#:playerLevel > 25)-> {
  -if(#:playerClass == "Thief")-> {
    -if(#:thisNPC.respect > 400)-> {
      ...
    };
  };
};
```

Just try and keep them simple.

### Switch

The syntax for a `switch` statement is like so:

```
-switch(something)-> {
  case1 -> "choice-1" ~ [1];
  case2 -> "choice-2" ~ [2];
// e.g. - let's assume 'variable' is a String value
// if its value is "admin", let's display an extra branch
  "admin" -> "admin-choice" ~ #adminPanel;
};
```

If you don't know what a `switch` is, you might know what a `select` does in some other languages. If you don't know what either of those do, the statement will take the value of a specific variable. In Java it's common for that value to be an `Enum`, which can only have specific values. Anyway, the statement will pick the correct 'case' based on the value of the variable. In the example above, with the variable `something`, if `something` is equal to `case1`, then the `choice-1` branch will be returned from the switch. Only one branch can be returned from the switch, but you can provide as many cases as you want.

If you want to specifically state that a certain case returns nothing, you can use the syntax below however it is not necessary and just serves as an FYI for someone who might read your file.

```
-switch(something)-> {
  // returns a branch
  case1 -> "choice-1" ~ [1];
  // doesn't return a branch
  case2 -> ~
};
```

See [referencing](https://github.com/dakodabutnot/choice/wiki/Referencing#methods) for information on the use of `#adminPanel` in this example, and the use of `#:playerLevel` in the previous examples.