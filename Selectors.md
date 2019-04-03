Sometimes you might want to make a branch of your structure only accessible when a specific condition is met, and you can use selectors to do that: 'If's and Switches. These work the same as they would in any other language, however with some limitations.

### If

The syntax for an `if` statement is like so:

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

Be careful when it comes to evaluating the boolean expressions here, since complicated logic is probably best kept within the codebase. You shouldn't be using massive expressions full of boolean operators. If you want to do that, it makes much more sense to move that into a function in your codebase and give the method an appropriate name.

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

...which is a badly thought-out example but I hope you get the gist.

You can probably also nest Ifs within each other, which would be what you should do for when you really wanna do what I just advised you not to do above.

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
-switch(variable)-> {
  case1 -> "choice-1" ~ [1];
  case2 -> "choice-2" ~ [2];
// e.g. - let's assume 'variable' is a String value
// if its value is "admin", let's display an extra branch
  "admin" -> "admin-choice" ~ #adminPanel;
};
```

See [referencing methods](https://github.com/dakodabutnot/choice/wiki/Referencing#methods) for information on the use of `#adminPanel` in this example, and the use of `#:playerLevel` in the previous examples.