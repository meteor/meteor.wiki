* Certain things are known not to work. These include TEXTAREA and SELECT tags.

### Fine-grained updates
* No more patching

### Plays nicely with jQuery
* Reactive classes like `<div class="foo {{bar}}">` interoperate perfectly with jQuery's `$(...).addClass(...)`.

### No more `{{#constant}}`, `{{#isolate}}`, or `preserve`
### New Template Parser
### `Template.foo` is not a function and does not return a string
* Instead of returning `Template.foo(...)`, return `Template.foo.withData(...)`

### `Meteor.render` has been removed
* Instead, use `UI.render` and `UI.insert`

### `{{...}}` walks up the template tree for fields or helpers 

### Spark has been removed
### Custom block helpers now invoke templates
* `{{> content}}`, {{> elseContent}}

### Rendered callback has new semantics
### Events use jQuery
