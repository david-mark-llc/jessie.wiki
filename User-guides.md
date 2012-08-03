Guides designed to help you use Jessie in your website application.

### General information

Jessie has a flat API. It is simply a collection of functions where `jessie` is the default namespace* to attach those functions to so that they are not on the global object.

	jessie.attachListener
	jessie.getDescendantsByClassName
	jessie.ajax
	jessie.parseJson
	jessie.forEach

*You can replace `jessie` with any name you want giving you that extra personal touch for your custom build.

Additionally you can use the builder to choose which functions you want in your custom build for your library.

### Renditions

Each function has one or more renditions. Each rendition is based on feature detection, feature testing and the context of your application i.e. what type of application are you building and what browsers are you supporting. You need to think about which rendition suits your context best.

Let's take a look at an example function with particular renditions:

`jessie.attachListener` is a function to add event listeners to dom nodes. It (currently) has three renditions:

1. W3C compliant `el.addEventListener` 
2. Microsofts implementation `el.attachEvent`
3. A combination of #1 and #2

If you're building a mobile only site or a site that only has to work in Chrome or Safari etc then rendition #1 will be perfect.

If you're building an intranet site that only has to work in IE7 then you can use rendition #2.

If you're building a site for many browsers then you will choose rendition #3 which is a combination of rendition #1 and rendition #2.

### Dynamic API

Most of the jessie functions are dynamic. This means the calling application should check the functions existence before using them allowing the application to degrade (as if JavaScript was turned off). Let's take an example:

	if(jessie.attachListener && jessie.ajax) {
		// write an application that relies on (and uses) attachListener and ajax
	}

A positive side effect of this design is that you have two choices of what to do when a particular function is not supported in a particular browser:

1. Degrade gracefully
2. Simply create another rendition that allows that function to work in another set of browsers. 

There will be no change to the application code meaning Jessie can grow or shrink as your project requirements change. 

Peter Michaux has an excellent article based on this concept found [here](http://peter.michaux.ca/articles/cross-browser-widgets).

### API documentation

Currently the documentation is very basic and the API could change for the better but for now this is what we have:

#### bind a function
	
	var boundFunction = jessie.bind(function() {}, this);

#### for each
	
	var arr = [];
	var context = this;
	jessie.forEach(arr, function(value, index, array) {

	}, context);	

#### attach event listener

	var listener = jessie.attachListener(el, "click", function(e) {
		jessie.cancelDefault(e);
		var target = jessie.getEventTarget(e);
	});

#### remove event listener
	
	var listener = jessie.attachListener(el, "click", function(e) {});
	jessie.detachListener(el, "click", listener);

#### attach window listener

	var listener = jessie.attachWindowListener("resize", function(e) {});

#### detach window listener
	
	var listener = jessie.attachWindowListener("resize", function(e) {});
	jessie.detachWindowListener("resize", listener);

#### add class to element

	jessie.addClass(el, "className");

#### remove class from element

	jessie.removeClass(el, "className");

#### check element has a class

	jessie.hasClass(el, "className"); // returns boolean

#### get element (by id)

	var el = jessie.getElement("id"); // returns element node

#### get element parent
	
	var parentEl = jessie.getElementParent(el);

#### get descendants by class name

	var descendants = jessie.getDescendantsByClassName(el, "className");

#### get descendants by tag name

	var descendants = jessie.getDescendantsByTagName(el, "span");

#### get ancestor by tag name

	var ancestor = jessie.getAncestorByTagName(el, "span");

#### get ancestor by class name

	var ancestor = jessie.getAncestorByClassNameName(el, "className");

#### get elements by selector

	var elements = jessie.query("ul li a.className");

#### check if an element is a descendant (child of) another element

	var isDescendant = jessie.isDescendant(parentEl, descendantEl);

#### get (inner) html

	var html = jessie.getHtml(el);

#### set (inner) html

	jessie.setHtml(el, "<p>injected</p>");

#### create element
	
	jessie.createElement("div");

#### ajax

	jessie.ajax("/some/url/", {
		method: "post",
		data: "key=value",
		success: function(responseText, xhr) {},
		fail: function(xhr) {}
	});

### mixin

	var target = { a: 1 };
	var source = { b: 2 };
	jessie.mixin(target, source); // target now has a property b with value 2
