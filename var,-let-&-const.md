In [the very first exercise](https://github.com/AHDesigns/learn-you-a-javascript-for-great-good/blob/master/01-intro/index.js), a variable was defined with the `var` key word.
You may also notice this at the top of the file:
```javascript
/* eslint-disable no-var, import/no-mutable-exports */
```

`eslint` is a 'linter' for JavaScript, which means it will help us catch mistakes and bad practices in our code:

> lint was the name originally given to a particular program that flagged some suspicious and non-portable constructs (likely to be bugs) in C language source code. The term is now applied generically to tools that flag suspicious usage in software written in any computer language.
>     [wikipedia: lint](https://en.wikipedia.org/wiki/Lint_%28software%29)

The use of `var` is often considered bad practice in modern JavaScript for reasons we won't worry about just yet.

As you may have guessed, by using that `eslint-disable` notation, we were able to tell `eslint` to ignore our bad practice of using `var`. *Try removing that line and see what happens, [assuming you have `eslint` set up for your editor](https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint)*.

You won't see the keyword `var`, in any exercises expect the first one; instead you'll see either `let` or `const`

`const` indicated the variable is 'constant' and cannot be reassigned, i.e:

```javascript
const a = 'foo';

a = 'butter'; // this will error and our program will stop execution
```

`let` is for when a variable can be reassigned, i.e:

```javascript
let b = 'bar';

b = 'butter'; // this is fine
b = 'cheese'; // this is also fine
```
