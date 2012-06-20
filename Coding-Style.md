## JavaScript

We don't write JavaScript. We write CoffeeScript. Our only JavaScript is in `app/assets/javascripts/vendor`, where we place unedited, properly-licensed libraries (such as jQuery).

## CoffeeScript

We aim for concise, maintainable, testable code.

* Indent with two spaces, not tabs
* Use parentheses in most function calls: `func(arg)`, not `func arg`, to stay consistent with zero-argument function calls.
* Don't use parentheses when passing a function as an argument, such as `func arg -> ...`, when the function goes to another line. This avoids a line that's just `)`.
* Models are CoffeeScript classes.
* Controllers and Views are jQuery-style: functions with local variables and callbacks, which behave like objects. They return their public interface as an object, for instance: `{ refresh: do_refresh }`.
* Classes may include mixins, which are functions that apply to constructors. Mixins may rely upon custom member variables, but since they can't affect the constructor these variables must be instantiated on demand.
* Unit-test everything.

Unit tests:

* Avoid the DOM whenever possible
* Are written in Jasmine BDD style