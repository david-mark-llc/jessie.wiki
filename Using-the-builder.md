#### About

If you have read the user guides you should understand how Jessie is designed and therefore understand how the builder needs to work.

The builder needs to be given a list of functions. Each function must specify which rendition to use. The builder will tell you if you're missing any dependencies. Then it will build you specified Jessie.

#### Installation

1. Install Node.js
2. Clone the repo
3. `cd` into the the directory for the repo
4. `npm install`

#### Run the builder locally

1. `cd` into jessie
2. `npm start`
3. Open localhost:1337 in your browser.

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