Welcome to the expressBuilder wiki!

Nice,this is great. 


If you know about express framework, and are familiar with task runners, then the following info might be a bit common knowledge.  TO the nature of this app, which is to bring the power to those who don't really know where to get started in all this technology there might be some useful info in there for somebody. 

So,

Some of the aims for this app:
Following good RESTful practice for JSON API usage, but having the ability to switch gears to more SOA oriented services easily, not being bound to any DBMS, and make something unique whose internal parts can be swapped (back end or front end) any time easily.  Switching DBMS for example only really affects model usage primarily, minor refactoring there.  Switching from sass to less for e.g. is entirely up to you. Using Gulp as your tasker, you can simply run an `npm remove --save gulp-less`, `npm --save gulp-sass`, then adjust the require on your file, change the line on the task itself from less() to sass(), then rebuild.  You also have a a few developer goodies like js lint/hinting processing server-side and client-side js, uglification, minification and other compressions, image compression, modern font implementations, and quick access to other npm modules that you might need.  The app is built through the task, and the logic and views are added in the src/ directory.  You maintain your code base with unit tests located in the tests/ directory.  

**Note**:
This project is not ready for real use, as i had intended it anyway.  Any one can use it however to build whatever they want with it, in its current state.  However, if you wait for a more recent commit there will be some new exciting features on the immediate horizon. 

- a switch for db drivers somewhere, or a clear separation and separate parking of non used drivers and (abstraction layers)
- a potential dashboard for the crud routes
- a real focus on api crud service being totally separate from everything to do with ui, and front end, 
- dialed in bootstrap responsive base style
- unit tests for all major controller and service chains
- an api documentor for all the REST routes  
