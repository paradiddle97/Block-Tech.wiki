# Templating
There were already three templating engines suggested in the lessons but also the following article explained the differences between Pug, EJS and Handlebars: https://blog.logrocket.com/top-express-js-template-engines-for-dynamic-html-pages/

## Pug 
Pug uses no opening or closing tags wich is very consusing for me personally. Variables in pug can be defined in two ways: Using the equals (=) sign or using the #{variable} syntax. To put partials in your HTML code you have to use the include keyword and then the partial you want to include. It's not the most dificult templating engine but for me it looks unstructured and it confuses me.

## EJS
EJS looks a lot more like HTML. It still uses the opening and closing tags so is doesn't really have a "new" language to learn. 
Variables are declared with EJS tags like this: <code> <%= name %> </code>. 
They can be used in different ways: <br>
<code> <%= </code> – Escape the provided value, and output it to the template <br>
<code> <%- </code> – Output the provided value without escaping. <br>
<code> <% – </code> Perform control operations such as using a conditional or loop. <br>
With EJS you also have to use the include keyword to put partials in your code. You would use it like this:
<code> <%- include('../partials/header'); %> </code>

## Handlebars
Handlebars also looks a lot like HTML but uses the variables with 2 or 3 braces — e.g., <code>{{variable}}</code> 
Unlike the other template engines, you have to register your partials in Handlebars before you can use them. 
You habe to import the module in your app.js file and use the registerPartials method like this:
<pre><code>
const hbs = require('hbs');
hbs.registerPartials(path.join(__dirname, 'views/partials'));
</code></pre>


## My Choice is EJS
For me EJS makes the most sense and lookt the easiest to learn. Also multiple people recommended it to me. I think the best thing is that it looks pretty much the samen as HTML and also that you have multiple options to use it with or without escaping. 