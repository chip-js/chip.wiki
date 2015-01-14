In this document you will learn what happens from the initial empty page loading into your browser until the page is fully rendered with Chip, and how each component in Chip fits into the whole. When you understand how Chip works it goes from magic to simple.

## Chip Components

There are only 9 components that make up all of Chip. These few pieces allow you to do a lot. They are:

Component  | Description
---------- | -------------------
Template   | HTML. Plain, simple, unadulterated HTML.
Binding    | A function registered to an attribute name. Run on elements that have the attribute.
Controller | An object to store data and functions on. Bindings can make HTML change when controller data changes.
Expression | A function compiled from text. This text often comes from HTML attributes. *Used by controller.*
Filter     | A function that expressions can use to alter their return value. *Used by expression.*
Observer   | An object which keeps track of the old value and new values returned from a function. *Used by controller.*
Route      | An object storing a regular expression and a handler function. The regular expression matches certain URLs.
Router     | An object that registers routes. Route handler functions are called when the URL matches the route.
App        | Pulls the other components together into a single interface.

## Page Flow

**Empty Page**: your Chip application starts off with a mostly empty HTML page. The page's job is to load the stylesheets and javascript the application needs to run.

**App creation**: your empty page needs to create a new Chip App.

**Page initialization**: your app will create a root controller, or application controller, for the whole page.

**Bindings processed**: your app will process the page, looking for attributes that have been registered with binding functions. When an attribute is found, the binding function is called.

**Controller data watched**: most binding functions will take the value of the attribute and treat is as an expression. They pass this string value into either `controller.exec()` or `controller.watch()`. The first will run the expression against the controller once, returning the result. The second will run the expression against the controller and call a callback function every time the results of the expression change (e.g. whenever `controller.person.firstName` changes if the expression is `person.firstName`). The controller uses the expression component and the observer component to accomplish this.

**Routing started**: you can call `app.listen()` when using routes. If you don't need multiple pages, you don't need to use the router component or call listen. Routing will then look at the URL and load templates into the first page element with the attribute `bind-route`.
