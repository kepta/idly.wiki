<h1 align="center">
  <br>
 🍚
  <br>
  IDLY-GL
  <br>
</h1>
<p align="center">
  <a href="https://badge.fury.io/js/electron-markdownify">
    <img src="https://user-images.githubusercontent.com/6966254/39964464-e91b3f56-56a2-11e8-80c8-27b915b9f41a.gif"
         alt="screeh">
  </a>
</p>
<div align="center">
A Mapbox-gl plugin for rendering Openstreetmap data.
</div>

<!-- toc -->

* [What does it do?](#what-does-it-do)
* [Demo](#demo)
* [User guide](#user-guide)
* [Usage](#usage)
  * [NPM](#npm)
  * [CDN](#cdn)
* [Example](#example)
  * [Using from NPM](#using-from-npm)
  * [Using directly in HTML](#using-directly-in-html)

<!-- tocstop -->

## What does it do?

Idly-gl is an easy to use mapbox-gl plugin to help you instantly add live Openstreetmap data. Mapbox GL JS is a JavaScript library that uses WebGL to render fast interactive maps. This plugin uses the Openstreetmap [API](https://wiki.openstreetmap.org/wiki/API_v0.6#Retrieving_map_data_by_bounding_box:_GET_.2Fapi.2F0.6.2Fmap) to render OSM data.

* It renders live osm data on mapbox-gl map.

![image](https://user-images.githubusercontent.com/6966254/39957287-340973d8-560e-11e8-92ee-73f4fdb85cd2.png)

* It tries to mimic [iD](https://github.com/openstreetmap/iD) editor's familiar styling.

![idly_id_style](https://user-images.githubusercontent.com/6966254/39957431-baeb8c86-5610-11e8-9b7f-a0aca9c884e2.gif)

* Dig deep🕵 into OSM entities, by interacting with them.

![screen](https://user-images.githubusercontent.com/6966254/38627360-d0e20dc8-3d7c-11e8-9398-31c2ca8c8d64.gif)

* Add to any existing mapbox-gl to give it OSM superpowers 💪.

![add_anytime](https://user-images.githubusercontent.com/6966254/39964382-137eb1ee-56a1-11e8-8883-c1ece2606764.gif)

## Demo

https://kepta.github.io/idly/idly-gl/

## User guide

Head over to User guide (https://github.com/kepta/idly/wiki/idly-gl/User_Guide.md).

## Usage

### NPM

```bash
npm i -S idly-gl
```

```javascript
import IdlyGl from 'idly-gl';

mapboxgl.accessToken = '<access_token>';

var map = new mapboxgl.Map({
  container: 'map', // container id
  style: 'mapbox://styles/mapbox/satellite-v9',
});
map.addControl(new IdlyGl());
```

(Note: If you are not familiar with setting up a mapbox-gl map or the access token, look [here](https://www.mapbox.com/mapbox-gl-js/example/simple-map/).)

### CDN

Make sure to add mapbox-gl and mapbox-gl css before importing idly-gl.

```HTML
<script src='https://api.tiles.mapbox.com/mapbox-gl-js/v0.44.1/mapbox-gl.js'></script>
<link href='https://api.tiles.mapbox.com/mapbox-gl-js/v0.44.1/mapbox-gl.css' rel='stylesheet' />
<script src='https://unpkg.com/idly-gl@latest/dist/idly-gl.js'></script>
```

```javascript
var idly = new IdlyGl.default();
map.addControl(idly);
```

Head over to the [wiki](https://github.com/kepta/idly/wiki/idly-gl/example.md) for more examples.
