# NodeJs

* [Install](#install-package-with)  
* [Run](#run-.js-file-as)  
* [Web Server](#web-server)

## Run .js file as  

    node <filename.js>  

## Install package with  

    npm install <package name>  

## Web Server  

    var http = require('http');

    http.createServer(function (req, res) {  
      res.writeHead(200, {'Content-Type': 'text/html'});  
      res.end('Hello World!');  
    }).listen(8080);  

