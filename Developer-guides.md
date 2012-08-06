Thinking of contributing to Jessie? This is the place for you.

To begin working on Jessie there are a few simple things you have to be aware of.

### Functions

You will most likely be contributing to a function. All functions can be found in their own folder under "functions" in the repo. Each function has a number of renditions. Which leads to renditions...

### Renditions

A rendition is an implementation of a function based on feature detection and/or testing. See the [user guides](https://github.com/rassie/jessie/wiki/User-guides) for more on this.

### Type checking

When type-checking put the type on the left hand side. It doesn't read as well but we have a good reason. The reason is that typos that exclude the second "=" will fail immediately, rather than creating an assignment.

	"string" == typeof whatever // good

	typeof whatever == "string" // bad

### File naming

For now each rendition should be held in a file called rendition#.js. So for example inside the attachListener folder we have three renditions:

* rendition1.js
* rendition2.js
* rendition3.js

Note: The number is not a version - it is an ID to represent a particular rendition. Each rendition is suitable depending on context. More on this above under "User guides > Renditions".

### Rendition structure

There are coding conventions used for each rendition and it should look something like this:

	/*global html,isHostMethod*/
	/*
	Description:
	The description of the rendition
	*/

	var theNameOfTheFunction;

	if(/* some feature detection*/) {
		theNameOfTheFunction = function(param1, param2) {
			/* some implementation based on the feature detection */
		};
	}

So let's break this down slightly:

	/*global html,isHostMethod*/

This tells the builder and jslint what the dependencies are for the rendition.

	/*
	Description:
	The description of the rendition
	*/

This is exposed in the builder web UI giving a description of what features this rendition relies on and to what context it is best suited.

	var theNameOfTheFunction;

This names the function and will ultimately be called using `jessie.theNameOfTheFunction`. It is `undefined` by default and gets assigned a function in the event the feature detection was positive. This is why the API is dynamic and puts the developer in control as mentioned above.

	if(/* some feature detection*/) {
		theNameOfTheFunction = function(param1, param2) {
			/* some implementation based on the feature detection */
		};
	}

This part varies - sometimes it's one line for detection and sometimes it's more involved. The principle is you detect a particular feature and assign that implementation to the function name variable when the feature detection has passed.

### Find code and tips to help contribute

David Mark has put many tips on CLJ so search for "David Mark Tip" and start to add renditions.

* [Attaching and detaching event listeners](https://groups.google.com/group/comp.lang.javascript/browse_thread/thread/b94b12547ed572f8?hl=en&noredirect=true)
* [The load problem and related matters](https://groups.google.com/group/comp.lang.javascript/browse_thread/thread/6d5575fd79d1169d?hl=en&noredirect=true)
* [How to Create an XHR object](https://groups.google.com/group/comp.lang.javascript/browse_thread/thread/4323efb65cebb31e/a4f28c7fbe305bca?hl=en&lnk=gst&q=ow+to+Create+an+XHR)
* [Properties and attributes](https://groups.google.com/group/comp.lang.javascript/browse_thread/thread/838804e32224601f/502a23cab0057bcd?hl=en&lnk=gst&q=tip+of+the+day+david)
* [Adding and removing host objects](https://groups.google.com/group/comp.lang.javascript/browse_thread/thread/d1f64857442e3b10/3d3d3d0174a46bcb?hl=en&lnk=gst&q=tip+of+the+day+david)
* [How to measure element dimensions](https://groups.google.com/group/comp.lang.javascript/browse_thread/thread/24fd33cc9f206ea0/8c8397bebd0a0188?hl=en&lnk=gst&q=tip+of+the+day+david)

You can also use David's MyLibrary code for reference.