The builder has been created using [Node.js](http://nodejs.org/) so you must install that first.

#### About

If you have read the user guides you should understand how Jessie is designed and therefore understand how the builder needs to work; it takes a list of functions. Each function must specify which rendition to use. The builder will tell you if you're missing any dependencies. Then it will build the jessie.js file for you to your specific needs.

#### Setup

1. Install Node.js
2. Clone the repo
3. On the command line navigate to /path/to/jessie/builder - in here you will find package.json
4. Run the command 'npm install' which will install all necessary dependencies
5. See usage on how to run the builder

#### Usage

There are two ways in which you can use the builder:

1. Through the CLI
2. Through the web UI

##### Command line

Options:

    -h, --help           output usage information
    -V, --version        output the version number
    -o, --output [file]  The file to output to (outputs to stdout by default)
    --minify             Minify the output using UglifyJS
    --namespace [name]   The name of the global variable to export

Example on Linux

	cd builder
	node command.js -o /path/to/jessie.js bind:1 attachListener:2 attachBoundListener:1 query:1 toArray:1

Example on Windows:

	cd builder
	node command.js getEventTarget:1 attachListener:2 delegateTagNameListener:1 > /path/to/jessie.js

##### Web UI

	cd builder
	node app.js

Now visit 127.0.0.1:1337 in your browser and you will be presented with a list of available functions (and renditions). Choose one rendition for every function you require and press "Download" and save the file.