# Getting Started

Download Chip and put it in a directory with the following HTML file.
```
<html>
<head>
  <script src="http://code.jquery.com/jquery-latest.js"></script>
  <script src="../dist/chip.js"></script>
  <script>
    $(function() {
      var app = {}
      $('#main').bindTo(app)
    })
  </script>
</head>
<body>
<header>
  <h1>My App</h1>
</header>
<div id="main">
  <label>Name:</label>
  <input type="text" data-value="name" placeholder="Enter a name here" autofocus>
  <button data-onclick="window.alert(name)">Say it!</button>
  <h2 data-if="name">Welcome <span data-bind="name"></span>!</h2>
</div>
</body>
</html>
```

You'll see that when you type a name in the text input the message on the page appears and updates as you type. You can probably guess what Chip is doing with the data-* attributes by the name, but we'll talk more about those later.

Like other popular frameworks, data is bound automatically in the page and is updated as it changes. Unlike other frameworks, Chip is small and provides only a bit more than its data-binding.

## Routing

To create a multi-page app Chip provides routing which allows you to load up templates and controllers for each page. You give a route a url and a name, then when you hit that URL in your app the template under that name will be displayed and the controller under that name (if any) will be bound to the template. The template will show up in an element designated with an attribute "data-route".

```
<html>
<head>
  <script src="http://code.jquery.com/jquery-latest.js"></script>
  <script src="../dist/chip.js"></script>
  <script>
    $(function() {
      var app = {}
      $('#main').bindTo(app)
    })
  </script>
</head>
<body>
<header>
  <h1>My App</h1>
</header>
<div id="main" data-route>
  <h1>An Error Occurred</h1>
  <p>You can place a message here to be displayed when JavaScript is turned off or there is a fatal JS error in the page. Or an HTML-only version of the page if you want!</p>
</div>

<script name="home" type="text/html">
  <h1>Hello!</h1>
  <p>Go see a personal <a href="/welcome">welcome message</a></p>
</script>

<script name="welcome" type="text/html">
  <label>Name:</label>
  <input type="text" data-value="name" placeholder="Enter a name here" autofocus>
  <button data-onclick="window.alert(name)">Say it!</button>
  <h2 data-if="name">Welcome <span data-bind="name"></span>!</h2>
</script>
</body>
</html>
```

When you go to this page you'll see "Hello!" and a link to the welcome page. That link will load up the welcome template from above. And you can use hashes or HTML5 pushState.

## Models, Controllers, Views

### Models

Chip allows you to build your own model layer. You can provide a service that loads and saves plain JavaScript objects and arrays, or you can create classes for each type of model object in your system and provide logic on the objects themselves.

While some people want to be told exactly how to build everything in their app, models are as custom as the business logic that drives them. Chip may provide light-weight model capabilities in the future, but jQuery.ajax should do everything you need.

### Controllers

There are two types of controllers in Chip: page controllers and item controllers. They are basically the same in function, but it is nice to have some distinction between the two.

Page controllers are loaded for each route that is matched and the template for that route is bound to it. If one has not been defined a plain object will be assigned as the page's controller.

Item controllers are instantiated for each item in a data-repeat list and those elements are bound to the item controller. Each controller instance has the model and the element set on it.

Both types of controllers provide data for the views that are bound to them. They also provide actions that the views can call on events such as on a button click or form submit. Controllers can trigger model loading, updates, and saving. They put model objects on themselves as properties that the view can bind to. For example, an account page controller may load the current user's information and store that user on itself like `this.user = loadedUserData`. Then the view can bind to is with `user.name` etc.

An example controller might look like this:

```
chip.controller('userAccount', {
  user: null,

  setup: function() {
    var self = this
    User.loadMe(function(err, user) {
      self.user = user
      syncView()
    })
  },

  saveUser: function() {
    this.errors = null
    var errors = this.user.validate()
    if (errors) {
      this.errors = errors
    } else {
      this.processing = true
      var self = this
      syncView()

      this.user.save(function(err, user) {
        self.processing = false
        if (err) {
          self.errors = [ err ]
        } else {
          self.user = user
        }
        syncView()
      })
    }
  }
})
```

You'll notice there are several calls to `syncView()` in the controller. This is required to make the HTML update after model changes. Some frameworks try to hide this necessary step by wrapping every asynchronous methods with their own (e.g. Angular's $timeout) but rather than trying (unsuccessfully) to hide it we eliminate a ton of complexity and custom framework knowledge by making you do this explicitly. The result is a smaller framework, less to learn, and fewer frustrations. It's all about tradeoffs, and we liked the tradeoff of calling `syncView()` much better than complicating the framework or writing boilerplate jQuery updates whenever a property changes.

### Views

The views are straight up HTML. This HTML is bound to it's controller. Attributes in the HTML signal bind-points and allow for the HTML to be updated when the controller or model is changed. New binding types can be created easily, allowing for app-specific extensions to your application.

Some examples of binding types are:
* `data-repeat` which copies the element for each item in the array it references
* `data-if` allows showing the element if the expression in the attribute is true or hides it if false
* `data-src` will change the src attribute of an image as the model changes (e.g. `data-src="user.avatarUrl"`)

These bindings are very similar to Angular.js directives and many work the same as Angular's equivalent. For a complete list with documentation see the [API](wiki/api) (coming soon).

A function that returns a valid jQuery element is what is needed to register a template. Templates can be stored in the page or provided as strings with your build-system. The following shows how you would retrieve a template within a script element using the name attribute. Note: Chip will do this automatically, looking for scripts with the attribute `type="text/html"` and adding them, but you can manually do this another way.

```
chip.template('userAccount', function() {
  return $('script[type="text/html"][name="userAccount"]').clone()
})
```
