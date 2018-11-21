# Angular Google Maps (AGM)
<img align="right" width="250" src="https://github.com/DavidDr90/KeepersMaps/blob/master/images/angular-google-maps-logo.png">

## Introduction:
The Angular Google Maps (AGM) is an open source library available under the MIT License. This library provider the user an easy way to implement and work with the Google Maps in any angular2 project. The AGM provide a basic functionality via @agm/core main library and more advanced use via the @agm/snazzy-info-window sub-library and @agm/js-marker-clusterer.

## Installation:
AGM gets shipped via the Node Package Manager. So make sure that you have NodeJS installed.
You can install the package with the following command: <br/>
#### `npm install @agm/core`

## Basic Use:
To implement a basic Google Maps inside our Angular2 project, after the NPM installation, we need to add the following to the html file: <br/>
#### `<agm-map [latitude]="lat" [longitude]="lng"> </agm-map>` <br/>
Where the lat and lng are the number that represent the wanted center of the map.
### Important:
For the map to display, we have to add the next lines to the css file: <br/>
#### `agm-map {`
####   &nbsp;&nbsp;&nbsp;  `height: 300px;`
#### `}`
Where the height can be any constant value in pixel that we want. Unfortunately you cannot use percentage value in this.

For advanced use of the map we can add the next events listener to the agm-map html object:
* (zoomChange)="onZoomChange($event)"
* (boundsChange)="boundsChange($event)"

Using the bounds change event listener will give use the map border in latitude and longitude and the zoom change event listener will return use the map distance from the display, meaning how match the map has details, where the value is zero is all the world and 22 is the most close point of view, the most detail map.
This events listener will help use to manage the display data on the map. 
## Work With Markers:
After we set up the basic map we can add marker on it. Marker is a mark on the map that indicate a specific place.
	


