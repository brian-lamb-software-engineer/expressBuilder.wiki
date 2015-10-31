The expressBuilder application can be used to rapidly scaffold a new web application. This new application if left to default will be a JS / HTML5 app, using bootstrap, and contain a CRUD, collections in a Mongo DB, a JS API document generator, a Jasmine test suite, SASS ready, font-awesome installed, bootstrap glyphicons installed, using jade templates.  There is a layotu template already built, and 2 full examples accessing models, using controllers, and having working CRUD examples. 

It is scaffolded quite simply: `git clone` this repo, running `npm install` in your project dir, then running `gulp compile-vendors && gulp build`. Your build will output to the www/ directory, to which you can host or deploy it how you like.

There is 2 built in servers.  One is a standard node express server started like this `./bin/www`, the other is a gulp live server, using livereload started like this `gulp develop`.
    
This scaffold is extremely scaleable, and is already being moreged to be able to use sql or postgres as well as m ongodb.    

Full (yet to be detailed) instructions to scaffold your new application:

-clone the repo

-cd to cd to cloned project dir in your terminal

-install your npm packages, i belive this is to run `npm install` from this project dir.  Some adjustments might be needed here if my brain is as offline as it seems, its really late.

-once you have all teh npm packaes installed, that are listed on the package.json, your good.  they should end up in the project/expressBuilder/node_modules directory, you can now run the purposed application. 


-First do a build of vendors
  `$ gulp compile-vendors`
  this will move vendors perscribed in the gulp task from your node modules into the vendor dir
  
-Now do a build from your source files
  `$ gulp build`
  This will move the src files into a new build output dir (e.g. www or public) for http hosting, refresh and viewing shortly. 