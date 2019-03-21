Choice uses `.choice` files, which are just renamed `.txt` files.

The most basic setup of a Choice file is like so:

```
=> {
  -> "choice-1", "Choice 1" ~ "Selected choice 1.";
};
```
A single '_branch_' takes the format as shown below.

`-> "choice-1", "Choice 1" ~ "Selected choice 1.";`

* `"choice-1"` - Required. The internal name of the branch. Should be **unique**.
    * `, "Choice 1"` - Optional. Extra space for a second name, usually an English (or whatever language) representation.
* `~` - Required. Indicates the start of the 'return' section of the branch.
    * Putting nothing after the `~`, not even a `;`, means that the branch 'returns' nothing.
* `"Selected choice 1."` - Example of a returned value. You can also return **boolean** `true` `false` values or **number** `42` `4.2f` values. You can return multiple values like you would an array `[]` in other languages. `["value1", false, "value3", 2]`
* `;` - Required if the branch returns something _or has another branch coming off of it_.

A branch can have other branches coming off of it, like so:

```
=> {
  -> "choice-1", "Choice 1" ~ "Selected choice 1." {
    -> "choice-2", "Another choice" ~ ["Selected choice 2.", 2];
    -> "choice-3", "Some other choice" ~ ["Selected choice 3.", 3, true];
  }
};
```