# Basic Engine JS Concepts

### MVC (Model View Controller)
EngineJS is component based with each component having its own model & view and the component itself becomes the controller. EngineJS lends some elements from React and Angular.

While the framework comes with a set of standard component the developer cam design their own based of class inheritance of the core component class.

### Two-Way Data Binding

A view can have markers that act as placehold for the data model properties.

example:

`<span>{{this.title}}</span>`

Also within the view an element can be set for observation whereby any data changes are automatically reflected in the model data. This means that as a user enter their data the underlining model data is being updated.

example:

`<input type="text" id="form1" class="form-control" en-bind="fullname}}" en-attr="value"en-observe="value">`

Building Blocks

EngineJS is build on:-

* Material Design for Bootstrap 4
* JQuery
* MomentJS
* PouchDB - CouchDB
* Handlebars JS
* Font Awesome
* Third party vendor packages

Third party packages include

* ckeditor
* chartjs
* datatable
* gmaps
* ico rangeslider
* tinymce

All files are loaded from an index.js file which includes the application package.json file for all the dependencies. This file invokes the include function that ensure the dependencies are loaded in the correct order based on the hierarchy in the package.
