## Getting started.

Can use DB Config
OR
npm init -y
npm install --save express body-parser cors ejs

var express = require('express');
var body-parser = require('body-parser');
var cors = require('cors');
var path = require('path');

var app = express();

app.use(body-parser());
app.use(cors());

app.set('views', path.join(__dirname, 'views'));
app.set('view engine', 'ejs');

app.get('/', function(request, response) {
response.render('index');
});

Create folder views
create file index.ejs

app.listen(8000, function() {
 console.log("heard on 8000")
});

EJS is a view engine

## Evaluate an injected variable into a view

Need opening and closing ejs tags to inject into EJS. <%= EJS %>

## For loops an arrays

Can create on the server side and then evaluate on the index side. Need to use EJS tags to call. 