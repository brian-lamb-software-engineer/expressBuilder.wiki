### TOC

* Procurement
* Launching / Load in browser
* Task flow
* Adding new Routes
* Scaffolding
* Live Reload
* Customizing Vendors
* Customizing DBMS
* Customizing Template Engines
* HTTPS SSL encrypted server

***

**Procurement**

* see procurement [here](https://github.com/wolfdogg/expressBuilder/blob/master/README.md) 


**Launching / Load in Browser:**

* see Bootstrapping [here](https://github.com/wolfdogg/expressBuilder/blob/master/README.md) 

* Currently, the application is set to host its HTTP server on port 3003.  This means that you want to access the ip of the server, followed by the port number.  If you are developing all from on your local machine, it will be e.g. `http://localhost:3000 `or `http://127.0.0.1:3000`.  If your terminal to which your controlling this server is not on the local machine, then if you want to access the server from the local machine, you will need to use the ip address of the server, e.g. `http://10.1.4.234:3000`.  

* Note, once you load the url, the website should be immediately available.  Check the output if the terminal where you started it from either a gulp task command(gulp develop, gulp gls), or the www script file(./bin/www), or `npm start`. 


**Task Flow:**

* see Task Flow [here](https://github.com/wolfdogg/expressBuilder/blob/master/README.md) 


**Adding new Routes:**

* To add a new route, you will need to make atleast one of two adjustments. Routes go the client-side controllers, using Express `Router()`.  The routes are located in controller/. If your route uses a model, then you will need to add a `use()` statement for the model on the server-side server file. On this server file, you can also add static routes for your assets as well, which are also `use()` statements.   
e.g. `app.use("/css", express.static(__dirname + '/css'));`

Note - for a Single Page Application these routes can all be pointed to '/' and some adjustments can be made to res.redirect for those.  More on that later.  


**Scaffolding:**

  * clone the repo

  * cd to cloned project dir in your terminal

  * ensure you have `npm` installed.  See [here](https://github.com/nvm-sh/nvm) for ways to do that using the recommended `nvm`  or [here](https://docs.npmjs.com/downloading-and-installing-node-js-and-npm) for more npm install methods and info.

  * install any needed npm packages, and configure them

  * adjust and gulp tasks accordingly.  This is mainly needed if you add any vendors.   

   * run `$ gulp compile-vendors`. which will compile in your new vendors. This will move vendors prescribed in the gulp task from your node modules into the vendor dir

  * Now do a build from your source files and test your changes `$ gulp build && gulp develop` 

  * alternatively to the two steps above, you can just run `$ gulp` which does them all.

**Live Reload:**

The live reload feature on this app, by default is hosted on port 35729.  For the most part this is inconsequential.  This was set up as such so that you will not need a browser plugin for the reload to happen.  More  [info on livereload here](http://livereload.com/).


**Customizing Vendors:**

* Vendors are considered to be the 3rd party open source modules that are added in by npm into your node_modules folder, but aren't the type that are JS modules that are directly required as such.  Also, its wise to note that these vendor additions are not only for JS modules, but other types of files as well, such as for CSS, fonts, etc..  All of these vendors, one added to the gulp vendor tasks, can then be processed by your tasker.  Look to the compile-vendors task to see examples of how to process them.  The destination should always be somewhere in the `paths.vendor` directory.  


**Customizing DBMS:**

* This is a new area, more to come. 


**Customizing Template Engines:**

* documentation needed here

**HTTPS SSL encrypted server**

adding a few lines to your www server, will get you also an https server, running with an ssl cert, so that you can start running secure connections.  You will need to generate a cert first for this before enabling the server.  You will also need to edit the lines that point to your cert, once you generate and migrate it to the server build dir.  

More info on this later.  Pretty much i think i will set it up as such that you only have to uncomment some lines to enable, and this will use a generic server.  Then some details on how to pull yourself out of that, into your own custom cert will follow.  

More later.  Until then, here's some DRAFT help:

Generate certs

* create authority

`$ cd projects/expressBuilderSite/etc/ssl`

`$ openssl genrsa -out ca.key 2048`

`$ openssl req -new -sha256 -key ca.key -out ca.csr`

`$ openssl x509 -req -in ca.csr -out ca.crt -signkey ca.key`

* create server cert

`$ openssl genrsa -des3 -out server.key 1024`

`$ openssl req -new -key server.key -out server.csr`

* remove password

`$ cp server.key server.key.org`

`$ openssl rsa -in server.key.org -out server.key`

* gen signed cert

`$ openssl x509 -req -days 365 -in server.csr -signkey server.key -out server.crt`

* Adjust your server to run the secure https version

  `var server,`

  `secureServer,`

  `app = require('../mmdb.js'),`

  `debug = require('debug')('mmdb:server'),`

  `fs = require('fs'),`

  `http = require('http'),`

  `https = require('https'),`

  `port = normalizePort(process.env.PORT || '3000'),`

  `securePort = 443,`

  `privateKey  = fs.readFileSync('./etc/ssl/server.key', 'utf8'),`

  `certificate = fs.readFileSync('./etc/ssl/server.crt', 'utf8'),`

  `ca = fs.readFileSync('./etc/ssl/ca.crt', 'utf8'),`

  `options = {`

    `key: privateKey,`

    `cert: certificate,`

    `ca: ca,`

    `requestCert: true,`

    `rejectUnauthorized: false`

`};`

`app.set('port', port);`

`server = http.createServer(app),`

`secureServer = https.createServer(options,app);`

`server.listen(port); `

`secureServer.listen(securePort);`

`server.on('error', onError);`

`server.on('listening', onListening);`

And launch the server, currently im only able to get this to work with sudo

`sudo gulp`