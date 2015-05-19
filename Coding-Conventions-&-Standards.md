## Angular Conventions
* Organize CSS files under `app/assets/stylesheets` so that it will be bundled by Rails
* Organize Image files under `app/assets/images`
* Organize Angular script files under `app/assets/javascripts`
  * `app.js` contains the app configuration, routes, etc.
  * `application.js` is used by Rails to specify which JavaScript files are bundled together
  * `utilities.js` contains useful global functions from Ben Morris
  * Directives go into the `directives` folder
  * Controllers, Templates and Services get grouped together under functional areas. See [this link](http://cliffmeyers.com/blog/2013/4/21/code-organization-angularjs-javascript) for details

