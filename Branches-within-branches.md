A branch can have multiple branches inside of it by using `{}` at the end of the initial statement.

```
-> "branch" ~ {
  -> "choice-1", "Choice 1" ~ 1;
  -> "choice-2", "Choice 2" ~ 2;
  -> "choice-3", "Choice 3" ~ 3;
};
```

This would mean that while we are 'inside' the branch named `branch`, we can access the branches within it, `choice-1`, `choice-2` and `choice-3`.

Branches built in this way can still utilise all of the functionality of a normal branch... 
```
-> "branch", "Branch" ~ ["string", 42] {
  ...
};
```
...but when the branch is 'selected' we move inside of the branch.

> The notion of a branch being 'selected' and how that behaviour is handled is completely up to an interpreter and isn't defined by this file format.
