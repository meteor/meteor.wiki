"Meteor UI" is a core package we're developing that overhauls Meteor's rendering system -- including Spark and the Template API -- to support fine-grained DOM updates and modular UI components.  Because Meteor UI is a big undertaking that makes significant changes to existing APIs, while introducing new ones as well, it will land on master in multiple stages.  This email describes the major changes to expect in the first stage, landing in the next month or two.

Meteor UI, Stage I includes a brand-new template parser and replaces Spark with a new rendering system.  Because these under-the-hood changes will have implications for many apps, we're rolling them out first, while keeping higher parts of the UI stack mostly the same.  For example, we're holding back on some major improvements to the Template API, including events, helpers, template instances, and callbacks, in order to keep the syntax the same for Stage I (except where noted below, notably the rendered callback).

Subsequent stages of Meteor UI will complete the picture with a full-fledged component system.  In addition to the features templates currently have, components will be extensible by subclassing, configurable, and support local reactive state and controller logic.  Supporting these features in natural, idiomatic ways has been the main guiding force of the internal architecture of Meteor UI.

The following sections, listed here, explain the major changes in Stage I of Meteor UI:

* No more `{{#constant}}`, `{{#isolate}}`, or `preserve`
* New Template Parser
* `Template.foo` is not a function and does not return a string
* `Meteor.render` has been removed
* Spark has been removed
* Custom block helpers now invoke templates
* Block helpers no longer allow a "nested" helper
* Rendered callback has new semantics
* Events use jQuery

For the adventurous user, you can play with the current work-in-progress version of the code on the "shark" branch, or by using the "rendering-preview-0" release (run your app with `meteor --release rendering-preview-0`). Expect major bugs and limitations.  We usually don't solicit feedback on code in such an unfinished state, but there's been so much interest and excitement about Meteor UI that we think our hardcore users might be willing to help bang on a buggy version.  We also want to know how these changes affect the patterns you use in your Meteor apps.  Even if some patterns are no longer possible, we believe that there will be new, more elegant patterns to take their place.


### No more `{{#constant}}`, `{{#isolate}}`, or `preserve`

Because `{{#constant}}`, `{{#isolate}}`, and `preserve` all existed to escape various consequences of the old rendering model, these directives have all been removed.

The new rendering model doesn't replace a template when its data changes, it just replaces its parts, like text nodes and element attributes.  This approach is not only more efficient, it means that DOM elements generally remain in place as long their parent elements and templates are not removed by an `#if`, an `#each`, or other conditional logic.  Even if a template's data context changes, or its parent's data context, or an attribute on an enclosing element, the changes are reactively propagated to where they affect the DOM, rather than causing whole parts of the DOM to replaced as before.  Structural changes to the DOM or template hierarchy are only made when a clear reason exists, and you can expect critical elements such as text fields and videos to be automatically preserved.


### New Template Parser

Meteor UI has a new template parser and compiler based on Handlebars, with the internal codename "Spacebars."  This parser allows us to do several things that were previously impossible.

HTML-aware updates.  The template parser now parses HTML tags in addition to stache tags, making finer-grained reactive updates possible, including attribute-level updates to DOM elements.

Component syntax.  If you have a component named MyWidget, you'll be able to invoke it using `{{> MyWidget}}`, or as a block with content: `{{#MyWidget}} ... content ... {{/MyWidget}}`.  Both syntaxes will take keyword arguments, so our parser will parse `{{> foo n=1}}` even though it's not legal Handlebars.  (See sections below for more about changes to block helpers.)

Precompilation.  The Spacebars compiler generates simple procedural code that calls an internal Meteor interface which in the future will perform either client-side or server-side rendering.  This is more efficient than either interpreting the template or parsing its HTML output at runtime.

Syntax extensions.  Handlebars syntax is extremely minimal, and we foresee adding some additional well-chosen extensions over time.  (We will also implement the top features of current Handlebars that are missing from Meteor, like `#each` that supports objects and lets you access the current index or key.)

Future pluggable template engines.  Having our own template parser marks a shift from trying to support existing template languages with only minor code changes.  It's become clear over time how much value comes from a great reactive templating experience, and our top priority in that area is figuring out what that looks like even if it's not possible to do using existing string-based template engines.  The good news, if you're a fan of other styles of template language, is that the long-term story actually just got better.  The interface between the Spacebars and Meteor UI packages opens the door for first-class pluggable template systems by providing a compilation target for third-party template compilers.


### `Template.foo` is not a function and does not return a string

The Spark templating model was engineered around the concept of a template as a function returning a string.  In the new world, templates don't construct strings, they construct reactive DOM through a rendering API (which can generate either HTML or DOM, for eventual server-side rendering).  You can write code manually against this rendering API, but in most cases it's easiest to use a template.

When components land (after Stage I), templates will be thought of as simple component classes, which can have subclasses and instances participating in a prototype chain, which may help explain why they are now objects rather than functions.

Here are the common cases for calling `Template.foo(...)` to get a string, and some new ways to do the same thing.

1. Helper calculates which template to display.

  Old:

  ```
  {{{post}}}

  Template.foo.post = function () {
    return Template[this.postName]();
  }
  ```

  New:

  ```
  {{> post}}

  Template.foo.post = function () {
    return Template[this.postName];
  }
  ```

  Template inclusions now search the namespace of helpers and data for template objects, so it's easy to programmatically choose which template to use.  This is a powerful feature, and will allow patterns like assigning one template as a helper of another so that it can be overridden.

2. Helper calculates which template to display, passing a data context to the template.

  Old:

  ```
  {{{post}}}

  Template.foo.post = function () {
    return Template[this.postName]({foo: "bar"});
  }
  ```

  New:

  ```
  {{> post}}

  Template.foo.post = function () {
    return Template[this.postName].withData({foo: "bar"});
  }
  ```

XXX==stop here===

3. Helper calculates how to wrap a template.

  Suppose you want to define a block helper `maybeDiv`:

  ```
  {{#maybeDiv isBlock}}
    ... content ...
  {{/maybeDiv}}
  ```
  
  If the argument `isBlock` is `true`, a `div` wrapper element is used, and if it's `false`, no wrapper element is used.

  We can now implement this block helper using a template, which would look something like:

  ```
  <template name="maybeDiv">
    {{#if arg}}
      <div>{{> content}}</div>
    {{else}}
      {{> content}}
    {{/if}}
  </template>
  ```

  XXX the name `arg` and the issue of how data contexts work here haven't been finalized, but the idea is that `content` and maybe `arg` are properties that all templates have.  We could also introduce special names like `@arg` when appropriate.

  If you want to drop down to the string level for some reason, there's the low-level "render buffer" API, which looks something like:

  ```
  maybeDiv = UI.Component.extend({
    render: function (buf) {
      if (this.arg)
        buf.write("<div>");

      buf.write(this.content);

      if (this.arg)
        buf.write("</div>");
    }
  });
  ```

  This API will not be documented as part of Stage I.  It should be rare that it's useful to use instead of a template.  There's no significant difference in the level of performance or element preservation between the two examples.  Reactive dependencies in `render` will cause a full re-render of the entire template and its sub-templates, while the template compiler simply doesn't generate code with non-isolated reactive dependencies that would cause such a re-render.  The bottom line is that any additional expressive power of writing a `render` method comes with the cost of falling back to a full re-render.

3. `Meteor.render` for rendering a template and inserting it into the DOM.  See next section. 


### `Meteor.render` has been removed

`Meteor.render` was a thin wrapper around `Spark.render` and used the old string-based paradigm.

The most common use of `Meteor.render` was for inserting some reactive Meteor UI content into an existing document.  You'll be able to do this using a new API that looks like:

```
UI.insert(Template.foo, document.body)

UI.insert(Template.bar, parentNode, beforeNode)

UI.insert(Template.baz.extend({data: myData}), containerDiv)
```

In other words, `UI.insert` instantiates a template and adds it as a child of some element in the DOM.

The reason Meteor UI doesn't have a simple way to create and return a document fragment, which you can then add to the document yourself, is that Meteor UI prefers to know when a template acquires a parent element.  For example, it attaches event handlers at that time.


### Spark has been removed

It should be clear from the above sections that Meteor UI's internals work very differently from Spark, Meteor's previous rendering system.

In Spark, rendering a template produced an annotated string of HTML, and updating a template required replacing it with a new string of annotated HTML.  This approach traced back to the idea, "templates are (just) functions," which dates back to the very beginning of Meteor, and fits with how traditional, server-side template engines work.  The main problem with this in a reactive setting was that replacing an entire template is too coarse an operation, even with Spark's match-and-patch algorithm (which required hints from the "preserve" directive and internally from the template engine, sometimes throwing mysterious errors like "Duplicate landmark").  Spark had to do a lot of work after receiving a chunk of annotated HTML to analyze the structure and update the DOM in a reasonable way.

Meteor UI maintains the tree of template instances (soon: component instances) in a much more explicit way, and gives each template ownership of its own DOM and responsibility for updating it.  The advantages of this model will become more and more clear as time goes on, with features like resuable widgets and animations.

The Spark API is therefore no longer available for use in conjunction with templating.

XXX We could still let people use Spark stand-alone in the name of back-compat, but they can create their own stand-alone Spark package if they *really* need to.  Most people probably shouldn't be using Spark.


### Custom block helpers now invoke templates

If you've defined any custom block helpers (those besides the built-in `#if`, `#each`, `#with`, and `#unless`), you'll have to convert them to templates.  See the `maybeDiv` example in the section above titled "`Template.foo` is not a function".

Today's templates are a special case of tomorrow's components, and it's super useful to be able to invoke a component and also pass a block a content.  The component may simply render the content with some behavior attached (like events), or enclosed in a wrapper element, or it may display the content conditionally or in a loop.


### Block helpers no longer allow a "nested" helper

Meteor has long supported a special extension to Handlebars block-helper syntax, allowing you to nest a second helper in the tag.  For example:

* From the docs: `{{#if isLeague "junior"}}`
* `{{#if equal a b}}`

This syntax is discontinued in the new parser.  It was never very elegant, but it is certainly expressive.  We plan to address these cases by introducing inline expressions into tags, in the style of Ractive.

XXX Link to a particular article where Rich explains why templates should have a little logic.


### Rendered callback has new semantics

The `rendered` callback now only fires once per template instance, when the template is first rendered.  Template instances are never re-rendered in the new rendering model.  We expect this to greatly simplify dealing with the `rendered` callback!

(In the future, components with custom rendering may receive multiple `rendered` callbacks in their lifetime, but only when they are completely re-rendered from scratch due to an invalidated dependency of their rendering code.)


### Events use jQuery

Event delegation uses jQuery's implementation rather than a custom-built global event capturing system.  Attaching event handlers closer to the templates that declare them has performance benefits, and jQuery's event implementation is the best out there at papering over IE quirks, and even differences in more recent browsers.  (Early Android browsers, for example, are now in the picture.)  Meteor developers who already use jQuery also benefit from an increasing level of interoperability.  For example, when Meteor removes elements from the DOM, it also cleans up jQuery event handlers that you bound external to Meteor.

The broader story is that there is some kernel of DOM compatibility code that every modern app needs.  For apps and sites that need to support the web at large, that kernel should probably come from jQuery's codebase, while for apps that only need to work on Chrome or iOS, say, the amount of code needed to provide features like event delegation -- basically to do "jQuery without the jQuery API" -- shrinks a lot but doesn't disappear.

If you don't use jQuery and are concerned about having a dependency on it, we are defining a "DOM backend" connector interface between Meteor and jQuery that will allow other libraries such as Zepto, or something even smaller, to play the same role.  As for today, there are suitable builds of jQuery starting at 17K on the wire, depending on whether you need IE 8 support and whether you want jQuery's extended selector syntax.  This is small considering that we haven't done much yet to optimize the downloaded code size of Meteor apps.  In the future, there's always the possibility of creating a super-slim jQuery build to bring the file size down more.

There's also the future possibility of using browser feature detection to download different code on different browsrs, so that only IE 8 would ever receive IE 8 compatibility hacks.


===XXX===



XXX Certain things are known not to work. These include TEXTAREA and SELECT tags.
XXX Mostly backwards compatible
XXX First preview release! Some rough edges, give us feedback!
XXX YMMV. If you have a large app you'll likely hit some issues.
XXX `{{> loginButtons}}` instead of `{{loginButtons}}`

### Fine-grained updates
* No more patching

### Plays nicely with jQuery
* Reactive classes like `<div class="foo {{bar}}">` interoperate perfectly with jQuery's `$(...).addClass(...)`.

### No more `{{#constant}}`, `{{#isolate}}`, or `preserve`
### New Template Parser
### `Template.foo` is not a function and does not return a string
* Old pattern: `{{{foo}}}`, `foo: function () { return Template.bar(...); }`
* New pattern: `{{> foo}}`, `foo: function () { return Template.bar.withData(...); }`

### `Meteor.render` has been removed
* Instead, use `UI.render` and `UI.insert`

### `{{foo}}` walks up the template tree for fields or helpers 
* `{{..}}` is no longer available. The implementation in Spark didn't adhere to the Handlebars spec.

### Spark has been removed
### Custom block helpers now invoke templates or functions

* `{{> content}}`, {{> elseContent}}

### Rendered callback has new semantics
### Events use jQuery