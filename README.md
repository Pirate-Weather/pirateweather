# Pirate Weather

**Free, open and documented weather forecasts for the whole world.** Pirate Weather turns public weather model and radar data into one fast API, using the same format as Dark Sky. The data is free to use, including in commercial projects.

**[Get a free API key](https://pirate-weather.apiable.io/)** · [Documentation](https://docs.pirateweather.net/en/latest/) · [API source code](https://github.com/Pirate-Weather/pirate-weather-code) · [Status](https://status.pirateweather.net/)

![Rain and snow over North America from Pirate Weather's radar, December 24, 2026](assets/images/radar-north-america.webp)

## Ten things Pirate Weather does

1. **Open and documented.** The [API code](https://github.com/Pirate-Weather/pirate-weather-code) is open source, and the docs explain [which model each number comes from](https://docs.pirateweather.net/en/latest/DataSources/). You can also run it yourself.
2. **Live radar, new in version 3.** [Global radar map tiles](https://docs.pirateweather.net/en/latest/API/radar/) show the past two hours and the next 90 minutes. They work with Leaflet, MapLibre and most apps built for Rain Viewer, with no API key.
3. **More than 20 weather models.** Forecasts combine models from NOAA, ECMWF, Environment Canada, DWD and FMI, using the best ones for each location. AI models from NOAA and ECMWF are available too.
4. **Lightning fast.** A full forecast typically takes less than 20 milliseconds of server time, from servers in Europe and North America.
5. **Historic data back to 1940.** Request any past hour in the same format as a forecast. In the US, the last 10 days use NOAA's 2.5 km analysis.
6. **Seasonal forecasts.** Ask for any day up to six months ahead. Past about nine days, treat the results as a trend, not a daily forecast.
7. **Minute-by-minute rain and snow.** The next hour's precipitation comes from live radar wherever there is coverage, and from high-resolution models elsewhere.
8. **A drop-in for Dark Sky.** Existing Dark Sky apps usually only need a new address and key. Text summaries come in more than 50 languages.
9. **More than the forecast.** The same request can include official weather alerts from around the world, air quality on 11 national and regional scales, nearby lightning, and a fire weather index.
10. **Ready for your project.** Use it with [Home Assistant](https://github.com/Pirate-Weather/pirate-weather-ha), [Python](https://github.com/Pirate-Weather/pirate-weather-python), or AI assistants through the [MCP server](https://docs.pirateweather.net/en/latest/#mcp-server). The first 10,000 calls each month are free.

## Try it

```
https://api.pirateweather.net/forecast/<API_KEY>/45.42,-75.69
```

[Sign up for a free key](https://pirate-weather.apiable.io/), or see a forecast in your browser at [merrysky.net](https://merrysky.net).

## Can I use it commercially?

**Yes.** You can use data from the Pirate Weather API in commercial apps, websites, products and services, on the free plan or a paid one. You don't need a separate license or permission.

- **Credit the source where you can.** Many of the agencies behind the data, such as ECMWF, ask for credit. The [data sources page](https://docs.pirateweather.net/en/latest/DataSources/) lists them all.
- **The code is separate.** Using the API puts no conditions on your own code. If you run or modify the [API source code](https://github.com/Pirate-Weather/pirate-weather-code) yourself, its AGPL license applies.

## Why

1. Weather forecasts are produced by government agencies using computational models; however, the data is hard to work with. Instead, there are a bunch of companies that take this data, process it, and provide easier to work with APIs. However, the steps that the data goes through aren't public or documented (for example, what do they mean by "percent of precipitation"?!?). I put this service together in order to provide a better way for people to know where their weather data is coming from and how it is being processed! 
2. The Dark Sky API is great, and widely used. Unfortunately, it shut down at the end of 2022, so in order to keep legacy services operating, I wanted to put a service together that would be drop-in compatible

## What's here
This repository holds the [API documentation](docs) and the [pirateweather.net](https://pirateweather.net/) homepage. The API itself is in [pirate-weather-code](https://github.com/Pirate-Weather/pirate-weather-code). Please [report bugs and request features](https://github.com/Pirate-Weather/pirateweather/issues) here.

## Support
Keeping this free and running isn't free, so [donations to support this project](https://github.com/sponsors/alexander0042) are greatly appreciated! Plus, recurring monthly donations let me raise a API limit, allowing more frequent weather refreshes! 
