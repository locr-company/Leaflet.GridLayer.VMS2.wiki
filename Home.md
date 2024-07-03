# Synopsis
`Leaflet.Gridlayer.VMS2` is a [Leaflet GridLayer](https://leafletjs.com/reference.html#gridlayer) extension for the [Leaflet Javascript library for interactive maps](https://leafletjs.com/). `VMS2` is an abbreviation for _Vector Map Server 2_.

It uses tiled vector data processed from [OpenStreetMap](https://www.openstreetmap.org/) and [Blue Marble Next Generation/SRTM, NASA](https://earthobservatory.nasa.gov/) to show and create print quality images of individually styled maps. Also custom GeoJSON data can be added to the map as well. Tiles and images will be rendered on the client machine so that there's almost no limit in map styling possibilities.

![Print quality map of sicily](https://github.com/locr-company/Leaflet.GridLayer.VMS2/assets/174459247/e4481e6e-41d6-45d0-bf12-3aaf5532b13a)
*A print quality map of sicily created by the VMS2*

# Quickstart
Here's a simple HTML source with a full screen Leaflet map as an example how to integrate the LOCR VMS2 extension. Please note that you have to replace `mySecretAccessKey` with your valid LOCR VMS2 key.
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

    <link rel="stylesheet" href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css"
        integrity="sha256-p4NxAoJBhIIN+hmNHrzRCf9tD/miZyoHS5obTRR9BMY=" crossorigin="" />

    <script type='module'>
        import 'https://unpkg.com/leaflet@1.9.4/dist/leaflet.js';
        import 'https://vms2.locr.com/api/vms2/Leaflet.GridLayer.VMS2.js';

        let map = L.map('map', {
            attribution: '&copy; <a href="https://maps.locr.com">LOCR</a>/<a href="https://osm.org/copyright">OpenStreetMap</a>/<a href="https://leafletjs.com/">Leaflet</a>',

            minZoom: 0,
            maxZoom: 19
        }).setView([40.74264002709531, -73.98107528686525], 12);

        let vms2Layer = L.gridLayer.vms2({
            accessKey: 'd0570ccc-bd3d-4a71-93ea-838b080b55fc' // <- Replace this with your valid LOCR VMS2 access key.
        }).addTo(map);
    </script>
</head>

<body>
    <div id='map'></div>
</body>

</html>
```
Link: [simple.html](https://maps.locr.com/vms2_wiki_examples/simple.html)