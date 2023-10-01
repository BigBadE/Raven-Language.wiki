After you've installed Raven-Wrapper and renamed it to Magpie, you should be able to run the command "magpie" and get the message "No build file found!". Try that again in the lib/test folder, and you'll get some output to the console (whatever code is in the src/main file). You can also run a single file by running the "magpie (file)" command.

Inside, you have to put the following code:
```
fn main() {

}
```

This defines a function called main. Functions are pieces of code that you can call multiple times, in the function you can include code:

```
fn main() {
    printf("Test!");
}
```

This will error because printf isn't imported. To fix that, add the following line to the top of the file:

```
import stdio;
```

So the whole code will look like:

```
import stdio;

fn main() {
    printf("Test!");
}
```

Raven also supports variables and operations like addition, subtraction, etc...:

```
fn main() {
    // This is a comment, Raven will ignore this.
    // This line will be equal to 0, because it's 3 / 12 and an integer, and integers can't have decimals so they round towards 0.
    let value = (1 + 2) / (3 * 4)
}
```

Besides strings and numbers, Raven also has arrays:

```
import stdio;

fn main() {
    let array = ["first", "second"];
    // This will print first
    printf(array[0]);
    // This will print second
    printf(array[1]);
}
```

Raven also has types. For example, unsigned (only positive) integers are "u64" because they are u (unsigned) and 64 bits. Arrays have square brackets on either side of their type, and strings have type str
These types are used to declare arguments for a function:

```
import stdio;

fn main() {
    let array = ["first", "second"];
    // Prints first
    printf(get_first(array));
}

// Returns the first element of the array
fn get_first(array: [str]) -> str {
    return array[0];
}
```

Every variable must have a type, but the compiler is smart enough to figure out the types of any variables you create. However, this can be an issue with functions that want to accept more than one type. Generics are a solution to this, and we can rewrite our last function to use them:

```
import stdio;

fn main() {
    let array = ["first", "second"];
    // Calls get_first with [T] = [str], which the compiler uses to figure out T = str.
    printf(get_first(array));
}

// Returns the first element of the array, substituting T for the type of array
fn get_first<T>(array: [T]) -> T {
    return array[0];
}
```