# Synopsis
`Leaflet.Gridlayer.VMS2` is a [Leaflet GridLayer](https://leafletjs.com/reference.html#gridlayer) extension for the [Leaflet Javascript library for interactive maps](https://leafletjs.com/). `VMS2` is an abbreviation for _Vector Map Server 2_.

It uses tiled vector data processed from [OpenStreetMap](https://www.openstreetmap.org/) and [Blue Marble Next Generation/SRTM, NASA](https://earthobservatory.nasa.gov/) to show and create print quality images of individually styled maps. Also custom GeoJSON data can be added to the map as well. Tiles and images will be rendered on the client machine so that there's almost no limit in map styling possibilities.

Just take a look at the [examples](https://github.com/locr-company/Leaflet.GridLayer.VMS2/wiki/Home/_edit#examples).

# Prerequisites
`Leaflet.Gridlayer.VMS2` requires a modern browser rendering engine ([WebKit, Blink, Gecko](https://en.wikipedia.org/wiki/Comparison_of_browser_engines)) to be fully functional for supporting all features. 

# Quickstart
A first example:
![simple](https://github.com/locr-company/Leaflet.GridLayer.VMS2/assets/174459247/04320912-bfa4-41b1-8659-7dcf98315cca)

And here's the HTML source for the example above showing how to integrate the LOCR VMS2 extension. Please note that you have to replace `myAccessKey` with your valid LOCR VMS2 key. Please refer to the [documentation](https://github.com/locr-company/Leaflet.GridLayer.VMS2/wiki/Home/_edit#documentation) on how to obtain the key.

```
<!DOCTYPE html>
<html>

<head>
    <title>VMS2 simple example</title>

    <meta charset='utf-8' />
    <meta name='viewport' content='width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no' />

    <style>
        body {
            padding: 0;
            margin: 0;
        }

        html,
        body,
        #map {
            height: 100%;
            width: 100%;
        }
    </style>

    <link rel="stylesheet" href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css"
        integrity="sha256-p4NxAoJBhIIN+hmNHrzRCf9tD/miZyoHS5obTRR9BMY=" crossorigin="" />

    <script type='module'>
        import 'https://unpkg.com/leaflet@1.9.4/dist/leaflet.js';
        import 'https://vms2.locr.com/api/vms2/Leaflet.GridLayer.VMS2.js';

        let map = L.map('map', {
            minZoom: 0,
            maxZoom: 19
        }).setView([37.45523781879053, 14.026794433593752], 9);

        map.attributionControl.setPrefix('');

        let vms2Layer = L.gridLayer.vms2({
            attribution: '&copy; <a href="https://maps.locr.com">LOCR</a>/<a href="https://osm.org/copyright">OpenStreetMap</a>/<a href="https://leafletjs.com/">Leaflet</a>',
            accessKey: 'd0570ccc-bd3d-4a71-93ea-838b080b55fc', // <- Replace this with your valid LOCR VMS2 access key.
            style: '4502'
        }).addTo(map);
    </script>
</head>

<body>
    <div id='map'></div>
</body>

</html>
```
Link: [simple.html](https://maps.locr.com/vms2_wiki_examples/simple.html)

# Documentation

## VMS2 Extension

Besides the typical import of the Leaflet plugin add this line:
```js
import 'https://vms2.locr.com/api/vms2/Leaflet.GridLayer.VMS2.js';
```
After creating the Leaflet map object you have to create and add the VMS2 layer:
```js
let vms2Layer = L.gridLayer.vms2({
    accessKey: 'myAccessKey' // <- Replace this with your valid LOCR VMS2 access key.
}).addTo(map);
```
**Note:** The LOCR VMS2 access key can be obtained by [contacting the LOCR team](https://maps.locr.com/en/contact).

### Layer creation

| Factory | Description |
| :- | :- |
| `L.gridLayer.vms2(<options>)` | Creates and returns a LOCR VMS2 map layer for the Leaflet map container. |

| Option | Type | Default | Description |
| :- | :- | :- | :- |
| `accessKey` | String | `''` | The VMS2 tile data access key. [Contact the LOCR team](https://maps.locr.com/en/contact) to obtain it. |
| `style` | String \| JSON | `'4201'` | A predefined LOCR [map style ID](https://github.com/locr-company/Leaflet.GridLayer.VMS2/wiki/Home/_edit#locr-styles) or a [custom style](https://github.com/locr-company/Leaflet.GridLayer.VMS2/wiki/Home/_edit#custom-style) definition in the JSON format. |
| `mapScale` | Number | `1` | Scaling factor for map display to simulate a bigger or smaller screen to retain the map area and visual style to fit in the Leaflet container. |
| `objectsScale` | Number | `1` | Dynamic style modifier. Scaling factor to scale the width of lines and the sizes of text and icon elements. |
| `detailOffset` | Number | `0` | Dynamic style modifier. Offset to be added to each layer style detail setting. |
| `zoomRangeOffset` | Number | `0` | Dynamic style modifier. Negative values will lower the `zoom_range` parameter values for each layer style.  |
| `allowedMapArea` | Boolean | `false` | Defines if a map will be created without having text and icons cropped by the border. Use `true` for creating printable maps. |




## Map styles

### LOCR map styles

### Custom map style




# Examples

## Simple

## Map image creation

## Map scaling

