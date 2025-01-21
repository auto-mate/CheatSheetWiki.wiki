# NodeJs

* [Async As Sync](#async-as-sync)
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

## Async As Sync  

Put everything inside the (async () => { })() format as it returns a promise

    // load sql module  
    var sql = require('mssql');  
    // show a date
    console.dir("1"+Date()+"\n");  

    // use async and await to make promises wait for completion before continuing  
    (async () => {  
        try {                  
            // sql.connect returns promise i.e. await  
            await sql.connect('Server=<>,1433;Database=<>;User Id=<>;Password=<>;TrustServerCertificate=true');  
            // sql.query returns promise i.e. await  
            const result = await sql.query`SELECT TOP 5 * FROM <>`;  
            console.dir(result);  
            sql.close();  
            console.dir("2"+Date()+"\n")  // these may be out of order if outside the ()() format
            console.dir("3"+Date()+"\n")  // these may be out of order if outside the ()() format
        } catch (err) {        
            console.dir(err.name);  
        }  
    })()  
