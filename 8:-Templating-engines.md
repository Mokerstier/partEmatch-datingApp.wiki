## Templating
Templating is used to build up html pages that are rendered with data from the database. Basically this is the engine that uses javascript to place the requested data in the view on the client-side.

### EJS
EJS uses plain HTML and when u want dynamic data rendered the syntax is quite clear:

`<% ../partials/nav-bar %> // this wil include a different file in your current template`
So the ejs-syntax can be used within plain html and vice versa.
Between the `<%` u can even write plain javascript `%>`

### PUG (Jade)
Pug has easy to learn syntax but relies on very specific use of indentation which makes it really hard to use. At least in my personal opinion. This would be a reason for me not to use this templating engine. Also it requires less syntax as for example ejs and its rather difficult to see where javascript is happening and where plain html is being written.

### Handlebars
Hadlebars looks allot like ejs
intstead of the `<% %>` syntax it uses `{{ dynamic data here }}` and has allot more rules considering syntax. Thats why it's a bit harder to understand and less easy to learn.

#### Conclusion
For my project I choose to use ejs because I think its easier to learn and understand. Also keeping in mind that all of the examples in class were given in this templating engine made the choice for me much easier.