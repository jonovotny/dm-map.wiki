This Wiki aims to provide step by step explanations on how to use the various features of [OpenLayers](https://openlayers.org/) (v7.2.2) to create a Google Maps-like combination of fantasy game maps. Some JavaScript knowledge will be required to adapt to code to your specific campaign.

# What is this all about?

Many of us have used Google Maps, Open Layers or one of the other online map systems out there that allow you to seamlessly zoom from a world map to a map of your country, and down to the streets of your neighborhood.  <img src="https://jonovotny.github.io/images/tiles-pyramid.png" width="262px" height="271px" align="right"/>

# Prerequisites / Setup

Building the map website is done using node.js and specifically the npm software module repository. You will need to install the [npm command-line interface](https://docs.npmjs.com/downloading-and-installing-node-js-and-npm) to be able to execute "npm" from the command prompt. This example was built with npm version 8.19.3.

External code needed to build the map webpage is downloaded via npm automatically, which is one of the advantages of using it. These external files in the "node_modules" directory might take up some space during development, but once you are finished and build the webpage for deployment only parts that are actually needed will be exported.

After installing npm, fork and check out the [example project "dm-map"](https://github.com/jonovotny/dm-map). The example includes some dummy images as stand in for maps, though I would recommend to not store image files (especially ones that you do not hold the copyright of) in public git repositories. Enter the checked out dm-map directory and initialize the npm environment by running:

    cd dm-map
    npm install

You can then start a local test server of the map by running `npm start` and opening [http://localhost:5173/](http://localhost:5173/) in your web browser.

# Setting up the Base Map

Once you have in

# Adding Detail Layers

# Regions and Labels

# Popups
