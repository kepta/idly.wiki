### Simple Example

You can simple use idly-gl directly from the CDN `unpkg` and put it in your HTML page.

_*Head over to mapbox-gl [documentation](https://www.mapbox.com/mapbox-gl-js/example/simple-map/) in case you aren't familiar with it.*_

```html
<html>
<head>
    <script src='https://api.tiles.mapbox.com/mapbox-gl-js/v0.44.1/mapbox-gl.js'></script>
    <link href='https://api.tiles.mapbox.com/mapbox-gl-js/v0.44.1/mapbox-gl.css' rel='stylesheet' />
    <script src='https://unpkg.com/idly-gl@latest/dist/idly-gl.js'></script>
    <style>
        #map { position:absolute; top:0; bottom:0; width:100%; }
    </style>
</head>
<body>
    <div id="map"></div>
    <script>
        mapboxgl.accessToken = 'your mapbox access token';
        var map = new mapboxgl.Map({
            style: 'mapbox://styles/mapbox/satellite-v9',
            center: [-74.0066, 40.7135],
            zoom: 18.5,
            hash: true,
            container: 'map'
        });
        var idly = new IdlyGl.default();
        map.addControl(idly);
    </script>
</body>
</html>
```

### Using with module Bundlers (Webpack, Rollup, etc)

If you have a modern javascript application, you can use npm to install `idly-gl` and then import it like any other npm module. Visit [API.md](https://github.com/kepta/idly/wiki/idly-gl/API.md)

```bash
npm install --save idly-gl
```

```Javascript
import IdlyGl from 'idly-gl';
import mapboxgl from 'mapbox-gl/dist/mapbox-gl';

mapboxgl.accessToken = '<access_token>';

var map = new mapboxgl.Map({
    container: 'map', // container id
    style: 'mapbox://styles/mapbox/satellite-v9',
});

map.addControl(new idlygl.IdlyGlPlugin());
```
