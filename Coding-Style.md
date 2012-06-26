## JavaScript

We don't write JavaScript. We write CoffeeScript. Our only JavaScript is in `app/assets/javascripts/vendor`, where we place unedited, properly-licensed libraries (such as jQuery).

## CoffeeScript

We aim for concise, maintainable, testable code.

* Indent with two spaces, not tabs.
* Use parentheses in most function calls: `func(arg)`, not `func arg`, to stay consistent with zero-argument function calls.
* Don't use parentheses when passing a function as an argument, such as `func arg -> ...`, when the function goes to another line. This avoids a line that's just `)`.
* Models and Views are CoffeeScript classes, because CoffeeScript classes are easy to read and easy to test.
* Controllers are jQuery-style: functions with local variables. They aren't classes because nobody generally calls methods on them.
* Classes may include mixins, which are functions that apply to constructors. Mixins may rely upon custom member variables, but since they can't affect the constructor these variables must be instantiated on demand.
* Everything should be Unit-tested.

Unit tests:

* Avoid the DOM whenever possible. (Views are an exception.)
* Are written in Jasmine BDD style.