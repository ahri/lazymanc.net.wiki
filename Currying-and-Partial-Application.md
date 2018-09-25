# Currying

Currying is the process of taking a multi-parameter function and turning it into a single-parameter function.

Let's take an example using JavaScript so you can follow along in your browser (hit F12, click "Console"):

```javascript
const add = (x, y) => x + y;
add(1, 2); // result: 3
```

To curry this function, all we need to do is add one more step to the definition, so instead of returning the result straight away, we instead take the first argument and squirrel it away for later use, giving back a new function. Let's have a look:

```javascript
const add_c = x => y => x + y;
add_c(1)(2); // result: 3
```

The definition is almost the same, but we added another arrow - looks weird eh? And now calling it looks weird too, because we can only pass in one argument per function. But we get the right result so at least nothing is broken!

So what's the point? Well, it allows you do nifty things like this:

```javascript
const add_one = add_c(1);
add_one(2); // result: 3
```

Ok, maybe "nifty" is over-egging it. Think of it like the Factory pattern - in OO languages we make special abstractions to add bits of data when convenient, producing "factories" that can later be executed to produce the object we really want. This basic idea is common to the Builder concept, too.

Let's consider that we want to allow a user to specify how wide the columns on their spreadsheet are, and pretend we're outputting that spreadsheet into a fixed-width ascii field so we have to make sure that short strings get padded out.

```javascript
const leftpad = (width, str) => str.padStart(width);
```

So we can remember this user configuration and use our `leftpad` function when we're outputting our spreadsheet:

```javascript
const user_config = 5;
// ... many lines of code later ...
leftpad(user_config, "foo"); // result: "  foo"
```

an alternative might be to use this currying technique - note that we have two arrows in our definition this time:

```javascript
const leftpad = width => str => str.padStart(width);
```

which we can then preload with this user configuration:

```javascript
const user_config = 5;
const configured_padder = leftpad(user_config);
// ... many lines of code later ...
configured_padder("foo"); // result: "  foo"
```

Hopefully this illustrates both what Currying is, and also provides familiar points of reference for a JavaScript programmer. This technique can be used to substitute for constructor parameters, factories and builders.

Ok, now let's compare Haskell vs. JS, where Haskell functions are automatically curried for us which is a bit neater than in JS where we manually curried our `add_c` function:

```haskell
add :: Int -> Int -> Int -- given two ints, give me an int back
add x y = x + y

-- JS: add_c(1)(2); // result: 3
add 1 2 -- result: 3

-- JS: const add_one = add_c(1);
add_one = add 1

-- JS: add_one(2); // result: 3
add_one 2 -- result: 3
```

And whilst the Haskell type notation probably looks a bit weird right now, it has the interesting effect that you can put parentheses around the types to illustrate what the type might look like in another language, note that these parentheses are valid syntax but are not required:

```haskell
add :: (Int -> Int) -> Int -- given two ints, give me an int back
add x y = x + y

add 1 2 -- result: 3
```

# Partial Application

You've probably figured this out already, but this term means that a function has received some, but not all of its arguments, so it's effectively a Factory (or a Builder, if it's waiting for a few more arguments!) until it's been fully applied and can return its result. The parenthesizing technique can be used to illustrate this:

```haskell
add :: Int -> (Int -> Int) -- given an int, return a function
add x y = x + y

add 1 2 -- result: 3
```

Think back to the first and second examples:

```javascript
const add = (x, y) => x + y;
const add_c = x => y => x + y;
```

In JavaScript we manually curried the `add` function, but in Haskell all functions are curried automatically so there's no need to differentiate between them, and because this is built into the language, application of the functions is the same whether they are accepting one or more parameters.