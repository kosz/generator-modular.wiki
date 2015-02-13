### 1) The way Google Recommendation sees the project root 

###### Quoting the Google Recommendation
> "We propose a recursive structure, the base unit of which contains a module definition file (app.js), a controller definition file (app-controller.js), a unit test file (app-controller_test.js), an HTML view (index.html or app.html) and some styling (app.css) at the top level, along with directives, filters, services, protos, e2e tests, in their own subdirectories."

###### Thoughts 

I see the base of an angular app (unlike a stand alone Module) as having 2 distinct levels. 

- the first level is the index.html file. this file is now rarely modified, and instead it contains some sort of ng-view routing related directive, that gives control over the SPA content, to a designated router. The index.html file, is often modified by automation scripts, making it a more special type of file, that we normally don't modify often, during the development process. Keeping this file separated at a very root level of the project, may make more sense.
- the second is the *main* route. Or call it *home* ... Basically the main page that shows under the */* route. This consists of: 
  - a route definition 
  - a route template 
  - a route controller 
  - any inner child angular components such as filters, directives or services, that may only be used by this route ( this is what we'd expect to have in any *route component* )

Based on this, we would actually split things into 3 different places: 

- the index.html file at the root of the project  
```html
<html ng-app="Modular">
  <head>
    <!-- auto:inject:css -->
    <!-- endinject -->
  </head>
  <body>
    <ng-view></ng-view>
    <!-- auto:inject:js -->
    <!-- endinject -->
  </body>
</html>
```