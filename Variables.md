### Branch variables

Within a branch we can add variables that are easily available to statements that are direct descendants of the branch, but not any statements that are 2 levels deeper than the branch.

We can define variables using `~>`, not to be confused with `->` which is to define a branch.

```
1 -> "choice" ~ {
2   ~> true;
3   ~> [true, false, "string", 42];
4   ~> {
5     key: "value"
6   };
7 };
```

These variables can be defined in one of the three different ways shown in the code block above, but only one `~>` can exist per branch.

To access them we use the `here` keyword in one of the three ways which depends on how your variables are defined.
* `~> true;` The keyword `here` directly translates to `true`.
* `~> [true, 2];` Add an index indicator after the `here` keyword: `here[1]` directly translates to `2`.
* `~> {name: "choice"};` Use the `.` to select a specific key. `here.name` directly translates to `"choice"`.


> _These different ways of defining variables should be taken into consideration when interpreting the file, since programmatically a getter with **no parameters** would be used for the first method, a getter with **one integer parameter** for the second (representing an index), and a getter with **one string parameter** for the third (representing the key)._

---

### Root variables

The root of the Choice file can also have variables defined within it, although they can be accessed freely throughout the entire file.

```
=> {
  ~> ["Some variables", 3.14f]
};
```

To access them we use the `root` keyword in the same ways as we would for branch variables.
* `~> true;` The keyword `root` directly translates to `true`.
* `~> [true, 2];` Add an index indicator after the `root` keyword: `root[1]` directly translates to `2`.
* `~> {name: "choice"};` Use the `.` to select a specific key. `root.name` directly translates to `"choice"`.

