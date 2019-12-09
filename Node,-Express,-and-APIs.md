Node.js is a server environment(open source).
* multi-platform
* user JS 
* asychronous programming

Node workflow
1. Sends task to computer
2. Prepare to handle incoming request
3. Server returns content to client computer

Node can:
* generate dynamic page content
* collect form data
* add, delete, modify data in DB

node js file example: 

var http = require('http');

http.createServer(function (req, res) {
  res.writeHead(200, {'Content-Type': 'text/html'});
  res.end('Hello World!');
}).listen(8080); 

Reference:
https://www.w3schools.com/nodejs/nodejs_get_started.asp