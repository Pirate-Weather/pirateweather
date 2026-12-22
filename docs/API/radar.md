# Radar Maps

Pirate Weather serves global precipitation radar as map tiles, ready to add to Leaflet, MapLibre, OpenLayers or any other map that takes standard web map tiles. You can animate the past two hours and a 90-minute forecast, both in 10-minute steps.

It runs [LibreWXR](https://librewxr.net), which follows the Rain Viewer v2 API, so most apps built for Rain Viewer only need a new address:

```
https://api.pirateweather.net/librewxr
```

!!! note "Beta"
	Radar maps are new. There can be short pauses in new images while they are updated.

* **No API key is needed,** and radar requests don't count towards your forecast quota.
* **The limit is 3,000 requests per minute** for each IP address. One map view loads many tiles, and an animation loads them again for every frame.

## List the frames

```
https://api.pirateweather.net/librewxr/public/weather-maps.json
```

This lists the frames available now. Fetch it again every few minutes, since frames older than two hours stop working.

```json
{
  "version": "2.0",
  "generated": 1797961706,
  "host": "https://api.pirateweather.net/librewxr",
  "radar": {
    "past": [
      {"time": 1797954600, "path": "/v2/radar/1797954600"}
    ],
    "nowcast": [
      {"time": 1797961800, "path": "/v2/radar/1797961800"}
    ],
    "colorSchemes": [
      {"id": 2, "name": "Universal Blue"}
    ]
  }
}
```

* `host`: The address to put in front of each `path`.
* `radar.past`: Observed frames, oldest first. The last one is the latest.
* `radar.nowcast`: Forecast frames, made by following how the precipitation is moving.
* `time`: The frame's time, in Unix seconds.

## Get a tile

```
{host}{path}/{size}/{z}/{x}/{y}/{color}/{smooth}_{snow}.{format}
```

For example, this is the latest frame over the northeastern United States and southern Canada:

```
https://api.pirateweather.net/librewxr/v2/radar/0/256/5/9/11/2/1_1.png
```

| Parameter | Values | Description |
| --- | --- | --- |
| `path` | From the frame list | Or `/v2/radar/0`, which is always the latest observed frame |
| `size` | `256`, `512` | Tile size in pixels |
| `z`, `x`, `y` | Zoom 0 to 12 | Standard web map tile coordinates. For higher zooms, let your map library enlarge the zoom 12 tiles |
| `color` | `0` to `14`, `255` | The [color scheme](#color-schemes) |
| `smooth` | `0`, `1` | `1` smooths the edges |
| `snow` | `0`, `1` | `1` shows snow in its own colors |
| `format` | `png`, `webp` | Image format |

Places with no precipitation return a transparent image.

To get one image centered on a location, put its latitude and longitude, both with decimals, in place of `x` and `y`:

```
https://api.pirateweather.net/librewxr/v2/radar/0/512/6/45.42/-75.70/2/1_1.png
```

### Overlays

Add these query parameters to the end of a tile's address:

* `lightning=dots` or `lightning=bolts`: Recent satellite-detected lightning.
* `arrows=dark` or `arrows=light`: The direction precipitation is moving. Use `dark` on light maps and `light` on dark ones.

### Color schemes

| ID | Name | ID | Name |
| --- | --- | --- | --- |
| 0 | Black and White | 8 | Dark Sky |
| 1 | Rainviewer Original | 9 | Datameteo Valerio |
| 2 | Universal Blue | 10 | Viper HD |
| 3 | Titan | 11 | MRMS CREF |
| 4 | The Weather Channel (TWC) | 12 | 33/40 Max Storm |
| 5 | Meteored | 13 | MetService NZ (Dark) |
| 6 | NEXRAD Level III | 14 | Windy |
| 7 | Rainbow @ Selex SI | 255 | Raw (grayscale) |

## Leaflet example

This adds the latest radar frame to an existing [Leaflet](https://leafletjs.com) map:

```javascript
const response = await fetch("https://api.pirateweather.net/librewxr/public/weather-maps.json");
const { host, radar } = await response.json();
const latest = radar.past[radar.past.length - 1];

L.tileLayer(`${host}${latest.path}/256/{z}/{x}/{y}/2/1_1.png`, {
  maxNativeZoom: 12,
  opacity: 0.7,
  attribution: 'Radar: <a href="https://pirateweather.net">Pirate Weather</a>, <a href="https://librewxr.net">LibreWXR</a>',
}).addTo(map);
```

## Coverage

Radar is used where national networks publish it, and satellite estimates fill in elsewhere. See [LibreWXR](../DataSources.md#librewxr) in the data sources for what is included. Coverage tiles show where there is data:

```
https://api.pirateweather.net/librewxr/v2/coverage/0/256/{z}/{x}/{y}/0/0_0.png
```

For precipitation at a single location as numbers, use the `minutely` block of a [forecast request](index.md) instead.
