This Wiki provides step by step explanations on how to use the various features of [OpenLayers](https://openlayers.org/) (v7.2.2) to create a Google Maps-like combination of fantasy game maps. Some JavaScript knowledge will be required to adapt to code to your specific campaign.

# What is this all about?

<img src="https://jonovotny.github.io/images/tiles-pyramid.png" width="262px" height="271px" align="right"/>

Many of us have used Google Maps, Open Layers or one of the other online map systems out there that allow you to seamlessly zoom from a world map to a map of your country, and down to the streets of your neighborhood. At every zoom level, new details are added that would have been too small to show in the previous overview map. Mapping services typically use tile pyramids to represent this map information, where each zoom layer has 4 times as many tiles as the previous one, which effectively doubles the maps scale. Starting with a single worldmap tile a level 0, level 1 has 4 tiles, level 2 has 12, ..., level n has 4 to the power of n tiles. This tiling approach is useful if you have detailed maps covering the entire globe for every single zoom level and the storage capacity to store all these tiles. If you want to zoom from a worldmap down to street level you would need around 13 zoomlevels and about 67 million tiles to cover the lowest level.  

<img src="https://jonovotny.github.io/images/tiles-pyramid-markers.png" width="262px" height="271px" align="left"/>

In a fantasy game setting this kind of data is of course (usually?) not available. Most often there will be an incomplete world map (leaving some space on the edges for the occasional unknown continent), maybe an overview map of your current country, and detailed layouts of cities and other important locations. Within each level of maps one might want to mark specific areas and points of interest.

***

Fortunately, opensource implementations of mapping software have become more inclusive to un-tiled images sources and custom coordinate systems (i.e. one that don't rely on our globes latitude and longitude). This project aims to give an example on how to use [OpenLayers](https://openlayers.org/) to :

* Combine multiple map images into a zoomable map that preserves their relative scales
* Add controls to manage the visibility of individual maps
* Create vector labels for geographic features like mountain ranges and cities
* Add popups to some of these features that might add additional information.
* Provide a distance measuring tool on the embedded maps.
* Combine all this into a static webpage to support simple webhosting solutions.

# Prerequisites / Setup

Building the map website is done using node.js and specifically the npm software module repository. You will need to install the [npm command-line interface](https://docs.npmjs.com/downloading-and-installing-node-js-and-npm) to be able to execute "npm" from the command prompt. This example was built with npm version 8.19.3.

External code needed to build the map webpage is downloaded via npm automatically, which is one of the advantages of using it. These external files in the "node_modules" directory might take up some space during development, but once you are finished and build the webpage for deployment only parts that are actually needed will be exported.

After installing npm, fork and check out the [example project "dm-map"](https://github.com/jonovotny/dm-map). The example includes some dummy images as stand in for maps, though I would recommend to not store image files (especially ones that you do not hold the copyright of) in public git repositories. Enter the checked out dm-map directory and initialize the npm environment by running:

    cd dm-map
    npm install

You can then start a local test server of the map by running `npm start` and opening [http://localhost:5173/](http://localhost:5173/) in your web browser. Once this demo project is working you can begin to adapt it to your mapping use case.

# Setting up the Base Map

Openlayers expects one map to be the base layer for all other (smaller) detail maps (termed overlay layers). This base layer should usually be the map covering the largest extent. Since you are unlikely to have game maps with latitude/longitude information for a planet model, instead you can use Openlayer's [static image layer](https://openlayers.org/en/latest/examples/static-image.html) using the extent of your base map in pixels as coordinates. Define the extent of your base layer as an array starting with the coordinates of the bottom left corner of your map followed by the coordinates of the top right corner. In most cases you'll want to use \[0, 0, image width, image height\]. (You might want to define wider borders if some of your overlay maps extend beyond the base layer). With the extent set, initialize a base map projection:

```
const baseExtent = [0, 0, 4763, 3411];
const projection = new Projection({
  code: 'map-image',
  units: 'pixels',
  extent: baseExtent,
  metersPerUnit: 1287.473
});
```

With this initialization we can also define the correct scale of the map for advanced features like measurement tools and dynamic scale bars. Measure a known distance on the map in meters, ideally a horizontal scale, and divide it by the distance in pixels to find the corresponding metersPerUnit value. In our example the printed map scale defined 120 miles (193121 meters) as 150 pixels, leading to a value of 1287.473 m/px. 

# Adding Detail Layers

# Regions and Labels

# Popups
