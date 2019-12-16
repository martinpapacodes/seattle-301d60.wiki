EJS stands for Embedded Javascript templating. It generates HTLM markup with Vanilla JS.

Install 
*npm - install ejs

Use 
*let ejs = require('ejs');
*let people = ['martin','biggie'];
*let html = ejs.render('<%= people.join(", "); %>, {people: people});


Options
*cache = cache compiled functions
*filename = used by cache and includes
*context = Function executiion context

Reference:
https://onecompiler.com/cheatsheets/ejs-embedded-javascript-templates