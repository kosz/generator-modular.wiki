A Module project, is meant to produce a module that is expected to be imported in multiple other applications, and is not expected to be deployed as a standalone Web Application. 

Project Structure

    ├── src
    │   ├── module                             - Module configuration files go here
    │   │   ├── module.js                      - module declaration file
    │   │   ├── module.scss                    - global CSS/SCSS can be written here
    │   ├── demo                               - A demo webapp. This is not part of the module 
    │   │   ├── demo.js                        - and it's only used to showcase the module's API
    │   │   ├── demo.scss                      - optional demo scss 

past this point the module looks like the a regular webapp :

    │   ├── assets                             - Custom assets: fonts, images, etc…
    │   ├── routes                             - Route feature directories go here.
    │   │   ├── main                           - App configuration files go here
    │   │   │   ├── index.js                   - The index.js of a route file, declares that route
    │   │   │   ├── main.controller.js         - routename.controller.js declares a controller for that route
    │   │   │   ├── main.controller.spec.js    - test file for the route controller
    │   │   │   ├── main.html                  - html template for the route
    │   │   │   ├── main.scss                  - a feature dir can encapsulate it's styles
    │   │   │   ├── test-directive             - any feature directory can contain child feature directories
    │   │   │   │   ├── test.directive.js      - any feature directory can contain child feature directories
    │   │   │   │   ├── test.directive.spec.js - any feature directory can contain child feature directories
    │   │   │   │   ├── test.html              - any feature directory can contain child feature directories
    │   ├── directives                         - Shared Directive feature directories go here.
    │   │   ├── example                        - A very elaborate directive structure example
    │   │   │   ├── example.html               - directives can optionally have their own templates
    │   │   │   ├── example.controller.js      - and optionally their own controllers
    │   │   │   ├── example.controller.spec.js - 
    │   │   │   ├── example.directive.js       -
    │   │   │   ├── example.directive.spec.js  - 
    │   │   │   ├── example.directive.spec.js  - and of course encapsulate their styles
    │   │   │   ├── exmple-service             - any feature directory can contain child feature directories
    │   │   │   │   ├── exmple.service.js      - services just like the rest get their own file and test
    │   │   │   │   ├── exmple.service.spec.js - services just like the rest get their own file and test
    │   ├── services                           - Shared Services feature directories go here.
    │   │   ├── resizer                        - A service example
    │   │   │   ├── resizer.service.js         - 
    │   │   │   ├── resizer.service.spec.js    - 
    │   ├── filters                            - Shared Filters feature directories go here.
    │   │   ├── colors                         - A filter example
    │   │   │   ├── colors.filter.js           - 
    │   │   │   ├── colors.filter.spec.js      - 

## Distribution Structure

A dist folder is created with a demo version of the Module. This dist folder contains a root level index.html, and a few directories : scripts, styles, fonts, images. The scripts and styles folders contain vendor and app css/js, where all the project files are concatenated and minified. 

The dist folder of a Module project is still in it's early stages. What's missing, is a dist version with no demo, so that demo code is not imported into other projects. 