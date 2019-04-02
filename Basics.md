Choice uses `.choice` or `.tree` files (treated exactly the same). 

_Keep in mind that Choice is a file format that should be interpreted by other languages and propagated accordingly._

The most basic setup of a Choice file is like so:

```
1 => {
2   -> "choice", "Choice" ~ "Selected choice 1.";
3 };
```

All lines and multi-line statements should end in a semi colon `;`.

### Root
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
### Make-up of a branch
In the first example on line 2 we had the simplest example of a branch.

`-> "choice", "Choice" ~ "Selected choice 1.";`

* `->` - **Required**. Signifies the start of a branch.
* `"choice"` - **Required**. The internal name of the branch. Should be **unique**. This can be used to specify a branch in the file.
    * `"Choice"` - **Optional**. Extra space for a human-readable display name. Must be separated by a comma from the internal name.
* `~` - **Required**. Indicates the start of the 'return' section of the branch. Putting nothing after this, not even a semi colon, means that the branch returns nothing.
* `"Selected choice 1."` - Example of a returned value, a string in this example.
* `;` - **Required** for all expressions except blank branches in selectors (covered later).

In the first example, in plain English, we have a choice named `choice` with a display name of `Choice`, and when that branch is 'selected', we get the string value `"Selected choice 1."`.

### Comments

Comments can be made within the file using `//`.

```
1 //A choice file
2 => {
3   //A branch
4   -> "choice", "Choice" ~ "Selected choice 1.";
5 //End of a choice file
6 };
```