### Root branch
Your Choice file must start with `=>` and encase the contents with `{}` and end with a `;`. Extra root parameters can also be set using string, boolean and/or number data types.

```
1 => "extra root parameter" {
2   ...
3 };
```

```
1 => ["string", 42, false, 3.14f] {
2   ...
3 };
```

However the interpreter wants to grab and assign these values, we don't care, but just make sure you stick to either **one single value** or **multiple values in an array** using `[]`.

### Decision branch
```
1 => {
2   -> "choice", "Choice" ~ "Selected choice 1.";
3 };
```

In the above example on line 2 we have the simplest example of a decision branch.

`-> "choice", "Choice" ~ "Selected choice 1.";`

* `->` - **Required**. Signifies the start of a decision branch.
* `"choice"` - **Required**. The internal name of the decision branch. Should be **unique**. This can be used to specify a decision branch in the file.
    * `"Choice"` - **Optional**. Extra space for a human-readable display name. Must be separated by a comma from the internal name.
* `~` - **Required**. Indicates the start of the 'return' section of the decision branch. Putting nothing after this, not even a semi colon, means that the branch returns nothing.
* `"Selected choice 1."` - Example of a returned value, a string in this example.
* `;` - **Required** for all expressions except blank branches in selectors (covered later).

So in that example, in plain English, we have a decision branch named `choice` with a display name of `Choice`, and when that branch is 'selected', we get the string value `"Selected choice 1."`.

### Comments

Comments can be made within the file using `//`. The interpreter hopefully won't be sneaky and read these.

```
1 //A choice file (root branch)
2 => {
3   //A decision branch
4   -> "choice", "Choice" ~ "Selected choice 1.";
5 //End of a choice file
6 };
```