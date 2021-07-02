Welcome to the dralexgreaney wiki!

## How to edit content
The text content is in these json files https://github.com/autumnfjeld/dralexgreaney/tree/master/src/json-data.
### For a non-developr :
* Go to the main repo page https://github.com/autumnfjeld/dralexgreaney
* Click the green Code button and download the repo
* You will need a text editor to edit the .json files (Do not edit in Google docs or Word)
* Open the zipped download and go the json files in this folder `dralexgreaney-master/src/json-data/`
* Locate the content you want to edit e.g. `teaching.json` or `group-members.json`
* If you have new [images](https://github.com/autumnfjeld/dralexgreaney/tree/master/media) for the website, read information below 
* Send the updated text files to autumn


Content specifications:

## General
* Images 
  - should be delivered in the lowest acceptable quality to minimize file size 
  - **jpg format** 
  - Remove all whitespace, borders etc around images--should be pure image
* JSON data structures
  - See source file [https://github.com/autumnfjeld/dralexgreaney/tree/master/src/json-data](https://github.com/autumnfjeld/dralexgreaney/tree/master/src/json-data)

## Landing (home) page
#### Image Sizes
* Pixel height can be variable, but image will scale to fill space, if far from the given ratio.
* desktop 1920px x (roughly) .6*width px  
* tablet 960px x (roughly) .65*width px
* mobile 576 px x (roughly) 1.76*width  (portrait)

## Research Teasers
#### Image Sizes
* square: 350px
#### Content Data structure
* [research-projects.json](https://github.com/autumnfjeld/dralexgreaney/blob/master/src/json-data/research-projects.json)

## Group Members
#### Image Sizes
* square: 250px
#### Content Data structure
 * [group-members.json](https://github.com/autumnfjeld/dralexgreaney/blob/master/src/json-data/group-members.json)