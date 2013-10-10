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

When you go to this page you'll see "Hello!" and a link to the welcome page. That link will load up the welcome template from above.
