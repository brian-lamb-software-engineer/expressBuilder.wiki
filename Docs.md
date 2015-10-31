### TOC

* Adding new Routes
* Scaffolding
* Customizing Vendors
* Customizing DBMS
* Customizing Template Engines

***

**Adding new Routes:**

**Scaffolding:**

  * clone the repo

  * cd to cloned project dir in your terminal

  * install your npm packages, i belive this is to run `npm install` from this project dir.  Some adjustments might be needed here if my brain is as offline as it seems, its really late.

  * once you have all teh npm packaes installed, that are listed on the package.json, your good.  they should end up in the project/expressBuilder/node_modules directory, you can now run the purposed application. 


  * First do a build of vendors
    `$ gulp compile-vendors`
this will move vendors perscribed in the gulp task from your node modules into the vendor dir

  * Now do a build from your source files
    `$ gulp build`

  * This will move the src files into a new build output dir (e.g. www or public) for http hosting, refresh and viewing shortly. 

**Customizing Vendors:**

**Customizing DBMS:**

**Customizing Template Engines:**