# Prerequisites
`Leaflet.Gridlayer.VMS2` requires a modern browser rendering engine ([WebKit, Blink, Gecko](https://en.wikipedia.org/wiki/Comparison_of_browser_engines)) to be fully functional for supporting all features. 

# Quickstart

Here's a HTML source for a [simple example](#simple-example) showing how to integrate the _locr VMS2_ extension. Please note that you have to replace `myAccessKey` with your valid _locr VMS2_ access key. Please refer to the [documentation](#documentation) on how to obtain the key.

```html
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

    <link rel='stylesheet' href='https://unpkg.com/leaflet@1.9.4/dist/leaflet.css'
        integrity='sha256-p4NxAoJBhIIN+hmNHrzRCf9tD/miZyoHS5obTRR9BMY=' crossorigin='' />

    <script type='module'>
        import 'https://unpkg.com/leaflet@1.9.4/dist/leaflet.js';
        import 'https://unpkg.com/@locr-company/leaflet-gridlayer-vms2@1.0.0/src/Leaflet.GridLayer.VMS2.js';

        let map = L.map('map', {
            minZoom: 0,
            maxZoom: 19
        }).setView([37.45523781879053, 14.026794433593752], 9);

        map.attributionControl.setPrefix('');

        let vms2Layer = L.gridLayer.vms2({
            attribution: '&copy; <a href="https://maps.locr.com">locr</a>/<a href="https://osm.org/copyright">OpenStreetMap</a>/<a href="https://leafletjs.com/">Leaflet</a>',
            accessKey: 'myAccessKey', // <- Replace this with your valid locr VMS2 access key.
            style: '4502'
        }).addTo(map);
    </script>
</head>

<body>
    <div id='map'></div>
</body>

</html>
```

# Documentation

## Leaflet.GridLayer.VMS2

### Import

Besides the typical import of the Leaflet plugin add this line:
```js
import 'https://unpkg.com/@locr-company/leaflet-gridlayer-vms2@1.0.0/src/Leaflet.GridLayer.VMS2.js';
```
or alternatively
```js
import 'https://cdn.jsdelivr.net/npm/@locr-company/leaflet-gridlayer-vms2@1.0.0/src/Leaflet.GridLayer.VMS2.js';
```
or
```js
import 'https://cdn.jsdelivr.net/gh/locr-company/Leaflet.GridLayer.VMS2@1.0.0/src/Leaflet.GridLayer.VMS2.js';
```

### Map layer creation

| Factory | Description |
| :- | :- |
| `L.gridLayer.vms2(<options>)` | Creates and returns a _locr VMS2_ map layer object for the Leaflet map container. |

| Option | Type | Default | Description |
| :- | :- | :- | :- |
| `accessKey` | String | `''` | The _locr VMS2_ access key. [Contact the locr team](https://maps.locr.com/en/contact) to obtain it. |
| `style` | String \| JSON | `'4201'` | A predefined locr [map style ID](#locr-styles) or a [custom style](#custom-styles) definition in the JSON format. |
| `mapScale` | Number | `1` | Scaling factor for map display to simulate a bigger or smaller screen to retain the map area and visual style to fit in the Leaflet container. |
| `objectsScale` | Number | `1` | Dynamic style modifier. Scaling factor to scale the width of lines and the sizes of text and icon elements. |
| `detailOffset` | Number | `0` | Dynamic style modifier. Offset to be added to each layer style detail setting. |
| `zoomRangeOffset` | Number | `0` | Dynamic style modifier. Negative values will lower the `zoom_range` parameter values for each layer style.  |
| `allowedMapArea` | Boolean | `false` | Defines if a map will be created without having text and icons cropped by the border. Use `true` for creating printable maps. |
| `zoomPowerBase` | Number | `2` | Base value for [zoom level](https://leafletjs.com/examples/zoom-levels/) calculation. Changing this requires to define a different [CRS](https://leafletjs.com/reference.html#crs) as well. |
| `printFormat` | [PrintFormat](#printformat) | | Print format definition. |
| `mapOverlay` | [MapOverlay](#mapoverlay) | | Map overlay. |

After creating the Leaflet map object you have to create and add the _locr VMS2_ map layer object:
```js
let vms2Layer = L.gridLayer.vms2({
    accessKey: 'myAccessKey' // <- Replace this with your valid locr VMS2 access key.
}).addTo(map);
```

### Methods

| Method | Returns | Description |
| :- | :- | :- |
| `getMapCanvas(<options>)` | Promise | Creates a map HTML5 canvas object based on the parameters provided by `options`. It returns a Promise which resolves by returning a map canvas. |

| Option | Type | Default | Description |
| :- | :- | :- | :- |
| `dpi` | Number | `300` | Map image resolution. Typically `300` for print quality maps. |
| `latitudeMin` | Number | | Minimum Latitude of the map bounding box. |
| `longitudeMin` | Number | | Minimum Longitude of the map bounding box. |
| `latitudeMax` | Number | | Maximum Latitude of the map bounding box. |
| `longitudeMax` | Number | | Maximum Longitude of the map bounding box. |
| `width` | Number | | Image width in pixels. |
| `height` | Number | | Image height in pixels. |

All options except `dpi` are mandatory for this function.

As an example for the correct `width` and `height` parameters to create a printable DIN-A4 portrait map image with `dpi = 300 dots per inch` yields: `width = 21 cm / 2.54 cm per inch * dpi ≈ 2480` and `height = 27.9 cm / 2.54 cm per inch * dpi ≈ 3295`.

**Note:** Latitude and Longitude values are identified by the EPSG:4326.

**Note:** The bounding box area is always within the rectangle defined by `width` and `height`. 



### PrintFormat

The `PrintFormat` object describes a print format to be used for the map display. The map display within the Leaflet container will be scaled in respect to the print format when this object is added to the map layer creation options.

#### Constructor

```js
const printFormat = new PrintFormat({ <options> })
```

| Option | Type | Default | Description |
| :- | :- | :- | :- |
| `width` | Number | | The width of the print map in `unitType` units. |
| `height` | Number | | The height of the print map in `unitType` units. |
| `unitType` | String | `'px'` | Unit type of typographic measurement defined by `width` and `height`. Allowed unit types are `'px', 'in', 'cm', 'mm', 'pt', 'pc'`. |

#### Methods

| Method | Returns | Description |
| :- | :- | :- |
| `getSize()` | `{ width, height, dpi }` | Returns the print size in `px` units including the `dpi` resolution. |



### MapOverlay

The `MapOverlay` object can be used for adding overlay layers like text, images and graphic objects atop of the map.

#### Constructor

```js
const MapOverlay = new MapOverlay({ <options> })
```

| Option | Type | Default | Description |
| :- | :- | :- | :- |
| `width` | Number | | The width of the overlay in pixels. |
| `height` | Number | | The height of the overlay in pixels. |

#### Methods

| Method | Returns | Description |
| :- | :- | :- |
| `add(<MapOverlayLayer> mapOverlayLayer)` | | |







## Map styles

### locr styles

Several predefined locr map styles are available.

| Style ID | Name | Description |
| :- | :- | :- |
| `4203` | "Classic" | Classic map style with a clean design. |
| `4531` | "Atlas" | Popular design styled for printed book of maps. |
| `4511` | "Vintage" | Vintage map style. |
| `4571` | "Comic" | Comic like design. |

Have a look at the [locr style examples](#locr-style-examples) for the visual appearances demonstration.

### Custom styles

Custom styles can be integrated as well if there's a special need for displaying OSM data layers. Styles are being defined in the JSON format.

Here's a very simple map style displaying the land and water bodies in a plain colors (see the "plain colored land and water style" in the [custom style examples](#custom-style-examples)).

```json
{
    "BackgroundColor": [
        130,
        168,
        205
    ],
    "BackgroundAlpha": 1,
    "Order": [
        "land",
        "naturalWater"
    ],
    "Layers": {
        "land": {
            "LayoutLayers": [
                "land"
            ],
            "ZoomRange": [
                0,
                100
            ],
            "Style": {
                "FillColor": [
                    235,
                    233,
                    228
                ]
            }
        },
        "naturalWater": {
            "LayoutLayers": {
                "Polygons": {
                    "natural": [
                        "water"
                    ]
                }
            },
            "ZoomRange": [
                0,
                100
            ],
            "Style": {
                "FillColor": [
                    130,
                    168,
                    205
                ]
            },
            "CompositeOperation": "destination-out"
        }
    }
}    
```

## Custom data

# Examples

## Simple example

A simple Leaflet integration for interactive maps: [simple.html](https://maps.locr.com/vms2_wiki_examples/simple.html).

![simple](https://github.com/locr-company/Leaflet.GridLayer.VMS2/assets/174459247/04320912-bfa4-41b1-8659-7dcf98315cca)

## Styling examples

### locr style examples

Examples for a split map with predefined locr map styles.

"Classic" and "Atlas": [styles1.html](https://maps.locr.com/vms2_wiki_examples/styles1.html).

![styles1](https://github.com/locr-company/Leaflet.GridLayer.VMS2/assets/174459247/1d8f4041-0f93-496b-92e0-9351440c2be6)

"Vintage" and "Comic": [styles2.html](https://maps.locr.com/vms2_wiki_examples/styles2.html).

![styles2](https://github.com/locr-company/Leaflet.GridLayer.VMS2/assets/174459247/aba2785d-da14-4817-8b20-00d7c4208f31)

### Custom style examples

Plain colored land and water style: [custom.html](https://maps.locr.com/vms2_wiki_examples/custom.html).

![custom](https://github.com/user-attachments/assets/c9595a58-6565-4b31-b1a2-f4542819464e)

## Map image creation example

Creating printable images without instantiating a Leaflet map container: [image.html](https://maps.locr.com/vms2_wiki_examples/image.html).

![image](https://github.com/locr-company/Leaflet.GridLayer.VMS2/assets/174459247/e922bef5-f7e7-49ad-ac10-1f3933df8748)

## Map scaling example

Four instances of Leaflet containers showing the same map area retaining their style, and, even more important, their details, on different map scaling factors (100%, 75%, 50% and 33%): [scaling.html](https://maps.locr.com/vms2_wiki_examples/scaling.html).

![scaling](https://github.com/locr-company/Leaflet.GridLayer.VMS2/assets/174459247/843fa1ff-149c-4c31-b31f-53e02802ad61)
