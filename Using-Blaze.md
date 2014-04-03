March 27, 2014

Blaze is an overhaul of Meteor's rendering system -- including Spark and the Template API -- to support fine-grained DOM updates, jQuery integration and simpler APIs.  Because Blaze is a big undertaking that makes significant changes to existing APIs, while introducing new ones as well, it will land on master in multiple stages.  This page gives an overview of the changes in the first stage, released with Meteor 0.8.0.

This preview implements Spacebars, a brand-new Handlebars-inspired template compiler and replaces Spark with a new template engine (in the 'ui' package).  Because these under-the-hood changes will have implications for some apps and packages, we're rolling them out first, while keeping the template API mostly the same (except where noted below, in particular the `rendered` callback).

[Additional notes](http://meteorpedia.com/read/Blaze_Notes) can be found on Meteorpedia, a community wiki.

### Upgrading to Blaze

**Most apps require few changes**, and the upgrade process guides you through most of them. Here are the changes that affect most apps:

* [No more `{{#constant}}`, `{{#isolate}}`, or `preserve`](#wiki-no-more-constant-isolate-or-preserve)
* [Rendered callback only fires once](#wiki-rendered-callback-only-fires-once)
* [HTML must be well-formed](#wiki-html-must-be-well-formed)
* [Conditional attributes with no value (eg `checked`, `selected`)](#wiki-conditional-attributes-with-no-value-eg-checked-selected)
* [No more 'tap' event](#wiki-no-more-tap-event)
* [Dotted helpers with numeric indices](#wiki-dotted-helpers-with-numeric-indices)
* `{{> loginButtons}}` instead of `{{loginButtons}}`


### Replacements for advanced Spark APIs

* [`Template.foo` is not a function and does not return a string](#wiki-templatefoo-is-not-a-function-and-does-not-return-a-string)
* [`Meteor.render` has been removed](#wiki-meteorrender-has-been-removed)
* [New pattern for defining custom block helpers](#wiki-new-pattern-for-defining-custom-block-helpers)
* `UI.getElementData` instead of `Spark.getDataContext`

### Added and deprecated APIs

* [`UI.body` is now a template corresponding to the entire `BODY` element](#wiki-uibody-is-now-a-template-corresponding-to-the-entire-body-element)
* [`Handlebars` namespace deprecated](#wiki-handlebars-namespace-deprecated)

### Internals

* [New Template Compiler](#wiki-new-template-compiler)
* [Fine-grained updates that play nicely with jQuery](#wiki-fine-grained-updates-that-play-nicely-with-jquery)
* [Events use jQuery](#wiki-events-use-jquery)


***

#### No more `{{#constant}}`, `{{#isolate}}`, or `preserve`

Because `{{#constant}}`, `{{#isolate}}`, and `preserve` all existed to escape various consequences of the old rendering model, these directives have all been removed. In addition, the `preserve-inputs` package has no
effect and is deprecated.

#### Rendered callback only fires once

The `rendered` callback now only fires once per template instance, when the template is first rendered into the DOM.  Template instances are never re-rendered in the new rendering model.  We expect this to greatly simplify dealing with the `rendered` callback!

If you depended on the old behavior, here's an example of how to [port a simple app](https://github.com/avital/meteor-ui-new-rendered-callback) using the old `rendered` semantics.

#### HTML must be well-formed

Due to the new template parser, your HTML must be well-formed. In Spark,
HTML parsing was done by the browser which is more lenient.

The following template in Spark:

```html
<template name="hello">
  {{#if bold}}<b>{{/if}}
    Hello {{name}}!
  {{#if bold}}</b>{{/if}}
</template>
```

would look like this in Blaze:

```html
<template name="hello">
  {{#if bold}}
    <b>Hello {{name}}!</b>
  {{else}}
    Hello {{name}}!
  {{/if}}
</template>
```

If the contents of bold section was larger, it could be extracted into a separate template instead of duplication of code.

In addition, our HTML parser doesn't currently fully implement
the HTML spec -- specifically, it [doesn't automatically close certain tags](https://github.com/meteor/meteor/issues/1842).

#### Conditional attributes with no value (eg `checked`, `selected`)
In Spark, the following code snippet works:
```js
<input type="checkbox" {{#if isChecked}}checked{{/if}} />
```

This is not yet supported on Blaze (you'll get an error). The replacement is:
```js
<input type="checkbox" checked={{isChecked}} />
```

When `isChecked` returns `null`, `undefined`, or `false`, the attribute is removed.

#### No more 'tap' event

Previous versions of Meteor ship with a synthesized 'tap' event, implementing a zero-delay click event on mobile browsers. Unfortunately this event never worked very well. We're eliminating it. Instead, use one of the excellent third party solutions.

#### Dotted helpers with numeric indices

In dotted helpers, use brackets around numeric indices, eg `{{currentUser.emails.[0].address}}` instead of `{{currentUser.emails.0.address}}`

#### `Template.foo` is not a function and does not return a string

The Spark templating model was engineered around the concept of a template as a function returning a string.  In the new world, templates don't construct strings, they construct reactive DOM through a rendering API (which can generate either HTML or DOM, for eventual server-side rendering).  You can write code manually against this rendering API, but in most cases it's easiest to use a template.

When components land (after the new template engine), templates will be thought of as simple component classes, which can have subclasses and instances participating in a prototype chain, which may help explain why they are now objects rather than functions.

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
  };
  ```

  New:

  ```
  {{> post postData}}

  Template.foo.post = function () {
    return Template[this.postName];
  };

  Template.foo.postData = function () {
    return {foo: bar};
  };
  ```

3. Dynamically render a template with a given data context

  Old:

  ```
  {{dynamicTemplate name="templateName" data=dataContext}}

  Template.foo.dynamicTemplate = function (opts) {
    return Template[opts.name](opts.data);
  };
  ```

  New: (Notably, in Blaze, keyword arguments to inclusion or block helpers
  are bundled into a single object which becomes the new data context)
  ```
  {{> dynamicTemplate name="templateName" data=dataContext}}

  <template name="dynamicTemplate">
    {{#with chooseTemplate name}}
      {{#with ../data}}  {{! original 'data' argument to DynamicTemplate}}
        {{> ..}}         {{! return value from chooseTemplate(name) }}
      {{/with}}
    {{/with}}
  </template>

  Template.dynamicTemplate.chooseTemplate = function (name) {
    return Template[name];
  }
  ```

  We acknowledge that this pattern is confusing and will likely change
  in the future.

4. Custom block helpers.  See section ['New pattern for defining custom block helpers'](#wiki-new-pattern-for-defining-custom-block-helpers).

5. `Meteor.render` for rendering a template and inserting it into the DOM.  See next section. 


#### `Meteor.render` has been removed

`Meteor.render` was a thin wrapper around `Spark.render` and used the old string-based paradigm.

The most common use of `Meteor.render` was for inserting some reactive Meteor UI content into an existing document.  At present, this is the API used to achieve this:

```
UI.insert(UI.render(Template.foo), document.body)

UI.insert(UI.renderWithData(Template.foo, {bar: "baz"}), document.body)

UI.insert(UI.render(Template.bar), parentNode, beforeNode)
```

In other words, `UI.render` instantiates a template and `UI.insert` adds it as a child of some element in the DOM. `UI.renderWithData` is like `UI.render` which also sets the data context.

(`UI.render` is what triggers the `created` callback; `UI.insert` is what triggers the `rendered` callback. It's possible we will make the names match better in a future refactoring.)

#### New pattern for defining custom block helpers

If you've defined any custom block helpers (those besides the built-in
`#if`, `#each`, `#with`, and `#unless`), you'll have to convert them.
Block helpers are now defined either as templates or as helper
functions that return templates.

Here are examples of the two ways to define custom block helpers.

1. Defining `{{#ifEven}}` as a template:

  Definition:
  ```
  <template name="ifEven">
    {{#if isEven value}}
      {{> UI.contentBlock}}
    {{else}}
      {{> UI.elseBlock}}
    {{/if}}
  </template>

  Template.ifEven.isEven = function (value) {
    return (value % 2) === 0;
  }
  ```

  Usage:
  ```
  {{#ifEven value=2}}
    2 is even
  {{else}}
    2 is odd
  {{/ifEven}}
  ```

  Within templates that are used as block helpers, use `{{> UI.contentBlock}}`
  and `{{> UI.elseBlock}}` to insert the main or else contents passed
  to your helper. When defining a block helper as a template, there is
  no way to access positional arguments. If keyword arguments are passed
  and no positional argument, the keyword arguments are bundled into
  an object which is set as the data context.

2. Defining `{{#maybeDiv}}` as a helper returning a template (via positional argument):

  This block helper accepts one boolean positional argument. In Blaze,
  the positional argument to a template inclusion or block helper now
  sets the data context. If it evaluates
  to `true`, a `div` wrapper element is used. Otherwise, no wrapper element
  is used.

  Definition:
  ```
  <template name="_maybeDiv_wrapInDiv">
    <div>
      {{> UI.contentBlock}}
    </div>
  </template>

  <template name="_maybeDiv_noop">
    {{> UI.contentBlock}}
  </template>

  UI.registerHelper('maybeDiv', function () {
    // extract boolean value from data context. the data context is
    // always an object -- in this case it's a wrapped boolean object.
    // https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean
    var isBlock = this.valueOf();

    if (isBlock)
      return Template._maybeDiv_wrapInDiv;
    else
      return Template._maybeDiv_noop;
  });
  ```

  Usage:
  ```
  {{#maybeDiv true}}
    contents
  {{/maybeDiv}}
  ```

3. Defining `{{#maybeDiv}}` as a helper returning a template (via keyword argument):

  This block helper does the same as the previous example, but it's argument is passed in a
  keyword argument named 'inDiv' rather than as a positional argument.
  In Blaze, keyword arguments to a template inclusion or block helper get bundled
  together into a single object, which is set as the data context.

  Definition (assuming the templates `_maybeDiv_wrapInDiv` and `_maybeDiv_noop` as before):
  ```
  UI.registerHelper('maybeDiv', function () {
    var isBlock = this.inDiv;

    if (isBlock)
      return Template._maybeDiv_wrapInDiv;
    else
      return Template._maybeDiv_noop;
  });
  ```

  Usage:
  ```
  {{#maybeDiv inDiv=true}}
    contents
  {{/maybeDiv}}
  ```


#### `UI.body` is now a template corresponding to the entire `BODY` element.

You no longer need to create a top-level container template to define helpers and event handlers. Define them directly on `UI.body`. The API is the same as for any other template. For example,

```js
UI.body.events({
  'click': function () {
    alert("clicked somewhere on the page");
  }
});
```



#### `Handlebars` namespace deprecated

* `Handlebars.SafeString` is now `Spacebars.SafeString`
* `Handlebars.registerHelper` is now `UI.registerHelper`



#### New Template Compiler

Meteor UI has a new template parser and compiler based on Handlebars, named "[Spacebars](https://github.com/meteor/meteor/blob/devel/packages/spacebars/README.md)."  This parser allows us to do several things that were previously impossible.

**HTML-aware updates.**  The template parser now parses HTML tags in addition to stache tags, making finer-grained reactive updates possible, including attribute-level updates to DOM elements.

**Component syntax.**  If you have a component named MyWidget, you'll be able to invoke it using `{{> MyWidget}}`, or as a block with content: `{{#MyWidget}} ... content ... {{/MyWidget}}`.  See section ['New pattern for defining custom block helpers'](#wiki-new-pattern-for-defining-custom-block-helpers).

**Precompilation.**  The Spacebars compiler generates simple procedural code that calls an internal Meteor interface which in the future will perform either client-side or server-side rendering.  This is more efficient than either interpreting the template or parsing its HTML output at runtime.

**Syntax extensions.**  Handlebars syntax is extremely minimal, and we foresee adding some additional well-chosen extensions over time.  (We will also implement the top features of current Handlebars that are missing from Meteor, like `#each` that supports objects and lets you access the current index or key.)

**Future pluggable template engines.**  Having our own template parser marks a shift from trying to support existing template languages with only minor code changes.  It's become clear over time how much value comes from a great reactive templating experience, and our top priority in that area is figuring out what that looks like even if it's not possible to do using existing string-based template engines.  The good news, if you're a fan of other styles of template language, is that the long-term story actually just got better.  The interface between the Spacebars and UI packages opens the door for first-class pluggable template systems by providing a compilation target for third-party template compilers. For example, there is a community-supported [Jade package](http://atmosphere.meteor.com/package/jade) on Atmosphere.

**SVG support.**  Meteor templates may now contain embedded SVG elements in browsers that support them. See https://github.com/meteor/meteor/tree/master/examples/clock

For a full description of Spacebars and how it differs from Handlebars take a look at the [Spacebars docs](https://github.com/meteor/meteor/blob/master/packages/spacebars/README.md).




#### Fine-grained updates that play nicely with jQuery

The new rendering model doesn't replace a template when its data changes, it just replaces its parts, like text nodes and element attributes.  This approach is not only more efficient, it means that DOM elements generally remain in place as long their parent elements and templates are not removed by an `#if`, an `#each`, or other conditional logic.  Even if a template's data context changes, or its parent's data context, or an attribute on an enclosing element, the changes are reactively propagated to where they affect the DOM, rather than causing whole parts of the DOM to replaced as before.  Structural changes to the DOM or template hierarchy are only made when a clear reason exists, and you can expect critical elements such as text fields and videos to be automatically preserved.

Thanks to this new model, Meteor will no longer assume it has complete control over rendered templates. This allows jQuery plugins to mostly work out of the box, even in the presence of template re-renders. For example, an element created with `<div class="foo {{bar}}"` interoperates perfectly with jQuery's `$('.foo').addClass(...)`. Here's a [short video](https://www.youtube.com/watch?v=ISNEhPG0wnA) demonstating using jQuery UI to create a reorderable list.

It's worth noting that Spark's match-and-patch algorithm is gone. Therefore, form fields (eg INPUT, SELECT, TEXTAREA, ...) generated via HTML strings returned from helpers will suffer from the "input preservation problem". When the helpers gets executed, the input field that is currently active will no longer be selected. To work around this, use templates instead of HTML strings to generate your forms.



#### Events use jQuery

Event delegation uses jQuery's implementation rather than a custom-built global event capturing system.  Attaching event handlers closer to the templates that declare them has performance benefits, and jQuery's event implementation is the best out there at papering over IE quirks, and even differences in more recent browsers.  (Early Android browsers, for example, are now in the picture.)  Meteor developers who already use jQuery also benefit from an increasing level of interoperability.  For example, when Meteor removes elements from the DOM, it also cleans up jQuery event handlers that you bound external to Meteor.

The broader story is that there is some kernel of DOM compatibility code that every modern app needs.  For apps and sites that need to support the web at large, that kernel should probably come from jQuery's codebase, while for apps that only need to work on Chrome or iOS, say, the amount of code needed to provide features like event delegation -- basically to do "jQuery without the jQuery API" -- shrinks a lot but doesn't disappear.

If you don't use jQuery and are concerned about having a dependency on it, we are defining a "DOM backend" connector interface between Meteor and jQuery that will allow other libraries such as Zepto, or something even smaller, to play the same role.  As for today, there are suitable builds of jQuery starting at 17K on the wire, depending on whether you need IE 8 support and whether you want jQuery's extended selector syntax.  This is small considering that we haven't done much yet to optimize the downloaded code size of Meteor apps.  In the future, there's always the possibility of creating a super-slim jQuery build to bring the file size down more.

There's also the future possibility of using browser feature detection to download different code on different browsers, so that only IE 8 would ever receive IE 8 compatibility hacks.