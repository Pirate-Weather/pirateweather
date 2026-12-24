# API Docs
This page serves as the documentation for the underlying data source algorithm for the Pirate Weather API - in short, it explains which parameter comes from where. Since the goal of this API to provide raw model data with as little processing as possible, results from the API should very closely match the model described in this document, with some minor differences due to interpolation. For detailed source-selection rules, see the [Forecast Source Selection README in the API code repository](https://github.com/Pirate-Weather/pirate-weather-code/tree/dev/docs/forecast-source-selection). 

## Data sources
Several models are used to produce the forecast. Most are hosted on [AWS's Open Data Platform](https://registry.opendata.aws/collab/noaa/), and the fantastic [Herbie package](https://github.com/blaylockbk/Herbie) is used to download and perform initial processing for many of them.    

### NOAA

#### Rapid Refresh Forecast System (RRFS)
The Rapid Refresh Forecast System [(RRFS)](https://www.nco.ncep.noaa.gov/pmb/products/rrfs/) is NOAA's next-generation high-resolution forecast model, built on the Unified Forecast System. RRFS version 1 became operational on November 3, 2026, running on a 3 km grid covering North America. Pirate Weather reads its 3 km CONUS output and its 13 km North American output.

RRFS is designed to run every hour, but in practice only the 15-minute sub-hourly product (the first 5 hours, CONUS only) updates every hour. Only the CONUS domain has 18-hour forecasts every 3 hours, and only the 00, 06, 12 and 18 UTC runs extend to 84 hours. The North American domain currently only has the 00, 06, 12 and 18 UTC runs.

Together with its ensemble version (REFS), RRFS version 1 replaced the NAM (including its 3 km nest), HiresW (except the Guam domain), SREF and HREF. It is planned to eventually replace the HRRR and RAP as well, but NOAA has not set a date for that changeover. Until then, the HRRR continues to run alongside RRFS and remains Pirate Weather's main high-resolution model.

!!! info "Availability"
    RRFS is operational at NOAA, but support for it in Pirate Weather is experimental. It is only used when `include=rrfs` is added to the request and may not be present for all forecast requests.

#### RTMA Rapid Update
The Real-Time Mesoscale Analysis Rapid Update [(RTMA-RU)](https://emc.ncep.noaa.gov/emc/pages/numerical_forecast_systems/rtma.php) provides real time analysis for the continental US and parts of Canada. The model runs every 15-minutes and combines the HRRR first guess with observations from satellites and station observations.

RTMA-RU blends a rapidly updating HRRR first guess with whatever observations are available at each 15-minute cycle, the analyses can sometimes show noticeable jumps from one update to the next. Changes in observation availability, timing, or quality—as well as shifts in how strongly the system weights those observations relative to the HRRR first guess—can cause sudden increases or decreases in the analyzed values. These cycle-to-cycle fluctuations are a normal artifact of the rapid-update data assimilation process, and they can appear in any variable, especially in areas with sparse or intermittent observational coverage.

#### RTMA
The Real-Time Mesoscale Analysis [(RTMA)](https://emc.ncep.noaa.gov/emc/pages/numerical_forecast_systems/rtma.php) is NOAA's hourly surface weather analysis. It combines a short-range model first guess with surface and satellite-derived observations using a two-dimensional variational (2DVar) analysis. RTMA is available about an hour after the analysis time and is meant for monitoring current conditions. URMA reruns the same system six hours later to add observations that arrived late. Pirate Weather uses the hourly CONUS RTMA for the most recent hours in the past, until the [URMA](#urma) analysis of the same hour arrives. Current conditions use RTMA-RU.

RTMA provides analyses for the continental US, Hawaii, and Guam at 2.5 km resolution, Alaska at 3 km, and Puerto Rico at 1.25 km. Over the continental US, the first guess is based on a downscaled HRRR forecast. It was historically blended with the 3 km NAM nest, which was retired in November 2026 when RRFS became operational. Fields include temperature, dew point, wind speed and direction, gusts, surface pressure, visibility, cloud cover, ceiling, and precipitation.

#### URMA
The UnRestricted Mesoscale Analysis [(URMA)](https://www.ncei.noaa.gov/access/metadata/landing-page/bin/iso?id=gov.noaa.ncdc%3AC01581) is NOAA's hourly surface weather analysis, combining model background fields with conventional and satellite-derived observations. It runs six hours after the analysis time to incorporate observations that arrived too late for RTMA. NOAA uses URMA to calibrate and verify the National Blend of Models.

URMA provides analyses for the continental US and Hawaii at 2.5 km resolution, Alaska at 3 km, and Puerto Rico at 1.25 km. Fields include temperature, dew point, wind speed and direction, gusts, surface pressure, visibility, and cloud cover. See [NOAA's RTMA/URMA overview](https://emc.ncep.noaa.gov/emc/pages/numerical_forecast_systems/rtma.php) for details of the analysis system.

Pirate Weather uses the continental US URMA grid for Time Machine requests less than 10 days old, where it takes priority over the other historical sources. Each analysis arrives about 7 hours after its hour, so [RTMA](#rtma) fills the hours URMA doesn't cover yet. The ingest job runs at 15 minutes past every hour UTC.

#### NBM
The National Blend of Models [(NBM)](https://vlab.noaa.gov/web/mdl/nbm) is a calibrated blend of both NOAA and non-NOAA weather models from around the world. Running every hour, with hourly steps for the first 36 hours and 3-hourly steps out to 8 days (192 hours), the NBM produces a forecast that aims to leverage strengths from each of the source models, as well as providing some probabilistic forecasts. Since the RRFS became operational, the NBM uses RRFS and REFS in place of the retired NAM and HiresW models. Pirate Weather uses the 2.5 km CONUS NBM, which is the primary source for most weather elements in the US (in Canada, the Canadian models come first).

#### HRRR
The High Resolution Rapid Refresh [(HRRR)](https://rapidrefresh.noaa.gov/hrrr/) provides forecasts over all of the continental US, as well as most of the Canadian population. 15-minute forecasts every 3 km are provided every hour for 18 hours, and every 6 hours a 48-hour forecast is run, all at a 3 km resolution. This was perfect for this project, since Dark Sky provided a minute-by-minute forecast for 1 hour, which can be loosely approximated using the 15-minute HRRR forecasts.

#### GFS
The Global Forecast System [(GFS)](https://www.ncei.noaa.gov/products/weather-climate-models/global-forecast) is NOAA's global weather model. Pirate Weather uses its 0.25 degree (about 25 km) output, which has hourly forecasts out to 120 hours and 3-hour forecasts out to 240 hours, from the runs every 6 hours. Here, GFS data is used wherever the higher-priority models listed in the tables below don't have data, and its history is kept for about 12 days for Time Machine requests. 

The GFS model also underpins the [GEFS](#gefs), its ensemble version.

#### AIGFS / AIGEFS
The AI Global Forecast System [(AIGFS)](https://www.emc.ncep.noaa.gov/emc/pages/numerical_forecast_systems/gfs.php) and AI Global Ensemble Forecast System [(AIGEFS)](https://www.emc.ncep.noaa.gov/emc/pages/numerical_forecast_systems/gefs.php) are NOAA's machine-learning-based global weather prediction models. Built using deep learning techniques trained on decades of reanalysis and operational data, these models provide competitive global forecasts at reduced computational cost. Pirate Weather uses their 0.25 degree output from the runs every 6 hours, with 6-hour forecasts out to 240 hours. AIGFS supplies pressure, temperature, wind and precipitation, and the 30 AIGEFS members are used for precipitation probability and intensity error.

!!! info "Availability"
    AIGFS/AIGEFS is only used when `include=aimodels` is added to the request and may not be present for all forecast requests.

#### GEFS
The Global Ensemble Forecast System [(GEFS)](https://www.ncei.noaa.gov/products/weather-climate-models/global-ensemble-forecast) is the ensemble version of NOAA's GFS model. By running different variations of parameters and inputs, 30 perturbed versions of this model are run alongside a control run, and Pirate Weather uses the 30 perturbed members at 0.25 degrees, with 3-hour forecasts out to 240 hours. The API uses the GEFS for precipitation probability, type, quantity and intensity error where higher-priority sources (such as the NBM, the ECMWF IFS ensemble, or REPS and GEPS in Canada) aren't available. Getting the precipitation probability number turned out to be one of the most complex parts of the entire setup, so I am very open to feedback about other ways it could be assigned!

#### CFS
The Climate Forecast System [(CFS)](https://www.ncei.noaa.gov/products/weather-climate-models/climate-forecast-system) is NOAA's coupled atmosphere, ocean, land, and sea ice model for seasonal forecasting. It runs four times a day and forecasts out to about nine months, at a much coarser resolution than the weather models above (about 100 km). Here, CFS data provides forecasts up to six months ahead, beyond the range of the other models. The API uses the 00Z run, checked twice a day, and only reads it for future-date requests whose day runs past the end of the GFS forecast. If the newest CFS run is more than 3 days old, future dates are limited to the GFS range.

The API uses the CFS `time_series` product, which holds 6-hourly output for a subset of the full forecast variables. The CFS has four ensemble members. Rather than running for a fixed number of hours, each member runs to the end of a calendar month, so its forecast gets shorter each day until the end date moves forward. Member 1 runs well past the six months the API uses. Members 2, 3, and 4 run for only about three to four months. For example, runs started on 14 November end at 00 UTC on 1 March, which is 107 days out. Once members 2, 3, and 4 end, only one member is left, so precipitation probability and precipitation intensity error are not available past that point.

!!! info "Variables"
    The `time_series` product does not include UV index, visibility, wind gusts, ozone, smoke, CAPE, lifted index, K-index, vertical velocity, convective inhibition, air quality pollutants, or precipitation type. The API estimates four of these from other CFS fields:

    * **Precipitation type** is rain or snow, based on the wet-bulb temperature.
    * **UV index**, **visibility**, and **wind gusts** are estimated from the available data.

    The other variables are not available from the CFS.

### ECMWF

#### ECMWF IFS
The European Centre for Medium-Range Weather Forecasts Integrated Forecasting System [(ECMWF IFS)](https://www.ecmwf.int/en/forecasts/documentation-and-support/changes-ecmwf-model) is a global numerical weather prediction model used for medium-range to long-range atmospheric forecasting. It combines a spectral atmospheric model, an ocean model, and advanced data assimilation techniques to produce some of the most accurate weather forecasts in the world. Probability results are also included from the Ensemble version of this forecast. Pirate Weather uses the 0.1 degree (about 9 km) open data from the 00 and 12 UTC runs, with 3-hour forecasts out to 144 hours and 6-hour forecasts out to 240 hours, and the 50-member ensemble for precipitation probability and intensity error.

The ECMWF IFS underpins many operational forecasting systems worldwide, serving as a benchmark for global models due to its strong performance in forecast skill, particularly for medium-range (3–10 days) predictions and ensemble probabilistic guidance.

#### ECMWF AIFS
The ECMWF Artificial Intelligence/Integrated Forecasting System [(ECMWF AIFS)](https://www.ecmwf.int/en/about/media-centre/aifs-blog) is a machine-learning-based global weather model developed by ECMWF. Trained on ERA5 reanalysis and IFS operational data, AIFS produces medium-range forecasts at competitive accuracy to the IFS at a fraction of the computational cost. Pirate Weather uses the 0.25 degree open data from the runs every 6 hours, with 6-hour forecasts out to 240 hours: the deterministic AIFS Single for most fields, and the 50-member AIFS ENS ensemble for precipitation probability, intensity error and type.

!!! info "Availability"
    ECMWF AIFS is only used when `include=aimodels` is added to the request and may not be present for all forecast requests.

### ERA5
To provide historic weather data, the ECMWF Reanalysis 5 (ERA5) is used. Pirate Weather keeps its own weekly archive of ERA5, copied from the [Google ARCO ERA5 dataset](https://console.cloud.google.com/marketplace/product/bigquery-public-data/arco-era5) and updated daily. Final ERA5 data is about 3 months behind real time, and the preliminary ERA5T data fills in up to about 5 days ago. Details on the Google implementation are available in [their repository](https://github.com/google-research/arco-era5).

!!! info "Historical requests"
    Time Machine requests use ERA5 wherever it has data. Pirate Weather also keeps about 12 days of GFS history, which fills the recent hours ERA5 doesn't cover yet, and [URMA](#urma) takes priority for requests less than 10 days old within its domain, with [RTMA](#rtma) filling the most recent hours that URMA doesn't cover yet.

### CMC

#### HRDPS
The High Resolution Deterministic Prediction System (HRDPS) is maintained by Environment and Climate Change Canada (ECCC). It carries out detailed physics calculations to provide high-resolution deterministic forecasts of atmospheric elements—such as temperature, precipitation, cloud cover, and wind—across most of Canada at a horizontal resolution of about 2.5 km. Operating out to 48 hours, the HRDPS runs up to four times daily, providing localized, high-fidelity regional weather data.

#### REPS
The Regional Ensemble Prediction System ([REPS](https://eccc-msc.github.io/open-data/msc-data/nwp_reps/readme_reps_en/)) is ECCC's regional probabilistic prediction system. Covering Canada and the United States at a 10 km resolution, REPS runs four times daily out to 3 days. It generates forecasts using a control member alongside 20 perturbed ensemble members (incorporating initial/boundary conditions and physical tendency perturbations) to model atmospheric uncertainty and deliver robust probabilistic weather insights.

#### GDPS
The Global Deterministic Prediction System ([GDPS](https://eccc-msc.github.io/open-data/msc-data/nwp_gdps/readme_gdps_en/)) is Canada's primary global numerical weather prediction system, operated by ECCC. Utilizing a coupled atmosphere (GEM), ocean, and sea ice (NEMO-CICE) framework, the GDPS provides global deterministic forecasts at a ~15 km resolution out to 10 days. Running twice daily, it supplies large-scale global meteorological guidance and boundary conditions that feed into regional and high-resolution Canadian modeling pipelines.

#### GEPS
The Global Ensemble Prediction System ([GEPS](https://eccc-msc.github.io/open-data/msc-data/nwp_geps/readme_geps_en/)) is ECCC's global ensemble model, designed to estimate forecast uncertainties driven by the chaotic behavior of the atmosphere. Running twice daily, the GEPS produces global probabilistic forecasts out to 16 days (and up to 39 days twice weekly) using a control member and 20 ensemble members perturbed via stochastic parameter methods. It provides widespread probabilistic guidance on temperature, precipitation, wind, and humidity.

### RAQDPS
[Regional Air Quality Deterministic Prediction System](https://eccc-msc.github.io/open-data/msc-data/nwp_raqdps/readme_raqdps_en/) is maintained by Environment and Climate Change Canada (ECCC) and provides high-resolution regional chemical weather forecasts over North America. It runs twice daily, offering hourly forecasts at a 10 km resolution for up to 72 hours. This model is highly effective for projects needing to track the localized transport, diffusion, and chemical transformation of surface pollutants-specifically ground-level Ozone (O<sub>3</sub>), Nitrogen Dioxide (NO<sub>2</sub>), and fine particulate matter (PM<sub>2.5</sub>)-making it a great fit for calculating regional Air Quality Health Indices (AQHI) or tracking active wildfire smoke plumes.

### RDAQA
[Regional Deterministic Air Quality Analysis](https://eccc-msc.github.io/open-data/msc-data/nwp_rdaqa/readme_rdaqa_en/) is Environment and Climate Change Canada (ECCC) hourly objective analysis of surface pollutants, which adjusts RAQDPS towards hourly observations from AirNow and the Canadian monitoring networks (no satellite or low-cost sensor data). Pirate Weather ingests the preliminary analysis, posted about 40 minutes after each hour. Close to a monitor it follows the monitor; between monitors it falls back towards RAQDPS.

### DWD

#### DWD MOSMIX
Deutscher Wetterdienst Model Output Statistics-MIX [(DWD MOSMIX)](https://www.dwd.de/EN/ourservices/met_application_mosmix/met_application_mosmix.html;jsessionid=B502689E741CA864089DA8955635E33B.live21064) is a statistically post-processed forecast product produced by the German Weather Service. Rather than a single numerical model, MOSMIX blends output from several global and regional models and applies bias corrections based on historical station observations. The result is high-quality point forecasts optimized for specific locations.

MOSMIX provides hourly forecasts for thousands of stations worldwide, though not all parameters are available at every station. Here, MOSMIX data is used wherever it is available, offering refined, observation-tuned guidance—particularly strong within Europe, where DWD’s station network is most comprehensive.

!!! note "Note"
    DWD MOSMIX uses a fairly aggressive filtering algorithm whenever confidence in the data is low or inputs are missing. If the gaps between data points are greater than 6 hours, the variable will be discarded from DWD MOSMIX and a fallback source used instead. 

### FMI

#### SILAM
[System for Integrated modeLling of Atmospheric coMposition](https://silam.fmi.fi) is a global-to-meso-scale dispersion model developed by the Finnish Meteorological Institute (FMI). It provides global coverage at a 20 km resolution, modeling over 100 chemical species and aerosols across the troposphere and stratosphere. Because it utilizes a hybrid Eulerian-Lagrangian approach, SILAM excels at simulating long-range, transboundary transport. It's uniquely suited for projects that need to account for dynamic, natural emissions alongside human ones-such as tracking desert dust storms, sea salt dispersion, global aviation safety risks, or real-time wildland fire emissions on a macro scale.

### Other Sources

#### LibreWXR
[LibreWXR](https://librewxr.net) is a free, open-source weather radar service. It combines national and regional radar networks, such as NOAA's MRMS in the US, ECCC's radar in Canada, and EUMETNET OPERA in Europe. Where no radar is available, it uses NOAA's satellite-based Enterprise Rain Rate (RRQPE), which covers 60°S to 70°N and updates every 10 minutes. From this observed precipitation, LibreWXR makes a 90-minute nowcast by tracking how the precipitation is moving. It also provides satellite lightning detections.

Here, LibreWXR is used for precipitation in the currently and minutely blocks wherever it has coverage, and its satellite lightning is used for `lightningCount` and the current nearest storm distance and bearing. It can be turned off with `exclude=librewxr`.

The radar itself is also available as map tiles: see [Radar Maps](API/radar.md).

**Looking for a weather model that's not listed?** Check the [existing model requests](https://github.com/Pirate-Weather/pirateweather/issues?q=is%3Aissue%20state%3Aopen%20label%3A%22new%20source%22) first. If it hasn't already been requested, submit a [new source request](https://github.com/Pirate-Weather/pirateweather/issues/new?template=new_source.yml).

## Forecast element sources

The tables below summarize the [Forecast Source Selection documentation](https://github.com/Pirate-Weather/pirate-weather-code/tree/dev/docs/forecast-source-selection), which describes the API's source-selection rules in detail.

The API selects the first non-missing value for each forecast element and timestamp, rather than choosing one model for an entire response. Sources must cover the requested location, pass freshness checks, and not be excluded by the request. Their data is interpolated to the minute or hourly time grid before selection. A forecast can therefore combine models and fall back to different sources as values become unavailable.

With `version=2`, `flags.sources` lists the models that supplied at least one returned value; without it, every model available to the request is listed. Neither identifies the source of each individual value. Daily and day/night values aggregate the selected hourly values without a separate model-selection pass. Time-machine requests use a separate historical-source path and do not use the real-time CMC, NBM, HRRR, or AI priorities below.

### Regions and priority modes

| Region | Definition |
| --- | --- |
| Canada | Inside Canada, including its waters: the point's time zone is one of Canada's time zones, so the choice follows the border. Open water takes the country of the nearest city. |
| North America outside Canada | North American model coverage outside Canada. |
| Global / standard | All other locations. |

All priorities run from highest to lowest. Only sources that cover the request point and supply the requested element are eligible. Regional models such as NBM, HRRR, RTMA-RU, and HRRR SubH are not global fallbacks simply because they appear in a generic ordering. HRRR SubH denotes the sub-hourly HRRR forecast.

ERA5 is only read for Time Machine requests, so its place in the orders below does not affect forecasts. CFS is only read for future-date requests past the end of the GFS forecast, and is last in every hourly, daily and currently order for the elements it has.

Exclude the CMC group with `exclude=cmc` or `exclude=cmcmodels`, or exclude individual models with values such as `exclude=hrdps,gdps,geps,reps`.

`include=aimodels` enables an explicit AI priority mode for all forecast blocks and excludes HRDPS, GDPS, GEPS, and REPS before their grids are read. In North America, AIGFS and AIGEFS are merged into the GFS and GEFS schemas; elsewhere, ECMWF AIFS is merged into the ECMWF IFS schema. Supported AI values take precedence over conventional sources, and conventional sources fill missing or unsupported AI values. Canada uses the North America order in this mode.

`include=rrfs` enables the experimental RRFS. RRFS then leads every element it supplies in every region, ahead of the AI models too. It provides no precipitation probability or error, the LibreWXR radar still replaces minutely intensity wherever it has coverage, and it is never used for Time Machine requests.

### Currently

For most current surface elements, the selector uses the following regional order, filtered to sources that supply the requested field.

| Region | Priority for compatible surface elements |
| :--- | :--- |
| Canada | RTMA-RU > HRRR SubH > HRDPS > GDPS > NBM > HRRR > ECMWF IFS > ERA5 > GFS > DWD MOSMIX > CFS |
| North America outside Canada | RTMA-RU > HRRR SubH > NBM > HRRR > ECMWF IFS > ERA5 > GFS > GDPS > DWD MOSMIX > HRDPS > CFS |
| Global / standard | RTMA-RU > HRRR SubH > NBM > HRRR > DWD MOSMIX > ECMWF IFS > ERA5 > GFS > GDPS > HRDPS > CFS |

| Region | Priority with `include=aimodels` |
| :--- | :--- |
| North America, including Canada | GFS (AIGFS) > ECMWF IFS > RTMA-RU > HRRR SubH > NBM > HRRR > DWD MOSMIX > ERA5 > CFS |
| Global / standard | ECMWF IFS (AIFS) > RTMA-RU > HRRR SubH > NBM > HRRR > DWD MOSMIX > GFS > ERA5 > CFS |

Current `precipIntensity`, `precipProbability`, `precipIntensityError`, `precipType` and the rain, snow and ice intensities are copied from the first minute of the minutely block and use the minutely priorities below. On a future-date request they come from the hourly data for the requested hour instead.

| Parameter | Dedicated source logic |
| :--- | :--- |
| uvIndex | Canada: HRDPS > GDPS > GFS-compatible source > CFS (estimated). Elsewhere: GFS-compatible source > GDPS > HRDPS > CFS (estimated). In Time Machine, ERA5 comes just before the GFS-compatible source. |
| ozone | Canada: GDPS > GFS-compatible source. Elsewhere: GFS-compatible source > GDPS. In Time Machine, ERA5 comes just before the GFS-compatible source. |
| visibility | The currently order filtered to RTMA-RU, HRRR SubH, NBM, HRRR, DWD MOSMIX, GFS-compatible source and CFS (estimated) |
| nearestStormBearing, nearestStormDistance | LibreWXR satellite lightning (nearest strike within 300 km in the last 15 minutes) > GFS-compatible source |
| lightningCount | LibreWXR satellite lightning within 15 km |
| smoke | HRRR > SILAM |
| feelsLike | NBM > GFS-compatible source > CFS (computed from its temperature, humidity, wind and solar radiation) |
| fireIndex | Derived from temperature, humidity, and windSpeed |

### Minutely

These priorities also supply the current precipitation fields. Wherever LibreWXR has coverage, its radar nowcast replaces the minutely precipitation intensity.

#### Conventional mode in Canada

| Parameter | Priority |
| :--- | :--- |
| precipIntensity | HRRR SubH > NBM > DWD MOSMIX > ECMWF IFS > GEFS > GFS > GDPS > GEPS > ERA5 |
| precipType | HRRR SubH > NBM > ECMWF IFS > GFS > DWD MOSMIX > GEFS > GDPS > GEPS > ERA5 |
| precipProbability | REPS > GEPS > NBM > ECMWF IFS > GEFS > ERA5 |
| precipIntensityError | REPS > ECMWF IFS > GEFS > GEPS |

HRRR SubH leads conventional intensity and type wherever it is available, followed by NBM. REPS leads Canadian probability and error; HRDPS and GDPS do not provide precipitation probability.

#### Conventional mode outside Canada

| Parameter | North America outside Canada | Global / standard |
| :--- | :--- | :--- |
| precipIntensity | HRRR SubH > NBM > DWD MOSMIX > ECMWF IFS > GEFS > GFS > GDPS > GEPS > ERA5 | HRRR SubH > NBM > DWD MOSMIX > ECMWF IFS > GEFS > GFS > GDPS > GEPS > ERA5 |
| precipType | HRRR SubH > NBM > ECMWF IFS > GFS > DWD MOSMIX > GEFS > GDPS > GEPS > ERA5 | HRRR SubH > NBM > DWD MOSMIX > ECMWF IFS > GFS > GEFS > GDPS > GEPS > ERA5 |
| precipProbability | NBM > ECMWF IFS > GEFS > GEPS > ERA5 | NBM > ECMWF IFS > GEFS > GEPS > ERA5 |
| precipIntensityError | ECMWF IFS > GEFS > GEPS | ECMWF IFS > GEFS > GEPS |

GDPS and GEPS are late minutely fallbacks outside Canada, after the GFS/GEFS family. CFS is not a minutely source.

#### AI mode

| Region | precipIntensity and precipType | precipProbability and precipIntensityError |
| :--- | :--- | :--- |
| North America, including Canada | AIGEFS > AIGFS > conventional fallback | AIGEFS > ECMWF IFS > NBM > conventional fallback |
| Global / standard | ECMWF AIFS > conventional fallback | ECMWF AIFS > conventional fallback |

AI models lead for every minutely element they support. CMC sources are not eligible in this mode.

### Hourly / Daily / Day/Night

Most hourly weather elements use the regional order below, filtered to compatible sources. For example, REPS and GEPS are skipped for temperature because they supply ensemble precipitation fields. Daily and day/night output aggregates the selected hourly values.

| Region | Conventional priority for compatible elements |
| :--- | :--- |
| Canada | HRDPS > REPS > GDPS > GEPS > NBM > HRRR > ECMWF IFS > ERA5 > GFS > GEFS > DWD MOSMIX > CFS |
| North America outside Canada | NBM > HRRR > ECMWF IFS > ERA5 > GFS > GEFS > GDPS > GEPS > DWD MOSMIX > HRDPS > REPS > CFS |
| Global / standard | NBM > HRRR > DWD MOSMIX > ECMWF IFS > ERA5 > GFS > GEFS > GDPS > GEPS > HRDPS > REPS > CFS |

| Region | Priority with `include=aimodels` |
| :--- | :--- |
| North America, including Canada | GEFS (AIGEFS) > GFS (AIGFS) > ECMWF IFS > NBM > HRRR > DWD MOSMIX > ERA5 > CFS |
| Global / standard | ECMWF IFS (AIFS) > DWD MOSMIX > GFS > GEFS > NBM > HRRR > ERA5 > CFS |

#### Precipitation in Canada, conventional mode

Hourly precipitation chooses its source separately for intensity, probability, accumulation, and error. ERA5 is only used by Time Machine requests.

| Parameter | Effective priority |
| :--- | :--- |
| precipIntensity | REPS > GEPS > HRDPS > GDPS > NBM > HRRR > ECMWF IFS > ERA5 > GEFS > GFS > DWD MOSMIX > CFS |
| precipProbability | REPS > GEPS > NBM > ECMWF IFS > ERA5 > GEFS > CFS |
| precipType | The model that supplied that hour's precipIntensity |
| Precipitation accumulation | REPS > GEPS > HRDPS > GDPS > NBM > HRRR > ECMWF IFS > ERA5 > GEFS > GFS > DWD MOSMIX > CFS |
| precipIntensityError | ECMWF IFS > GEFS > GEPS > REPS > CFS |

#### Precipitation outside Canada, conventional mode

For North America outside Canada, NBM and HRRR lead, followed by ECMWF IFS, GEFS, GFS, GEPS, GDPS, DWD MOSMIX, REPS and HRDPS, subject to each element's source coverage. For global locations, a valid DWD MOSMIX station forecast is considered before ECMWF IFS. The rest of the order is the same, and CFS is last everywhere. See the linked [source-selection documentation](https://github.com/Pirate-Weather/pirate-weather-code/tree/dev/docs/forecast-source-selection#hourly-daily-and-daynight-precipitation) for the precipitation-specific rules.

#### Daily and day/night precipitation probability

The daily and day/night `precipProbability` is not the maximum of the hourly probabilities. The ensembles (REPS, GEPS, ECMWF IFS and GEFS, and AIGEFS/AIFS in AI mode) store which members have precipitation each hour, and the API reports the share of members with precipitation at any hour of the window. The first ensemble in the precipitation probability order that covers the whole window is used, and the result is never below the window's highest hourly probability. Time Machine requests use the highest hourly probability.

#### Element-coverage exceptions

These hourly elements use dedicated source sets instead of the full generic regional stack.

| Parameter | Source logic |
| :--- | :--- |
| uvIndex | Canada: HRDPS > GDPS > GFS-compatible source. Elsewhere: GFS-compatible source > GDPS > HRDPS. ERA5 in Time Machine and CFS (estimated) for future dates. |
| ozone | Canada: GDPS > GFS-compatible source. Elsewhere: GFS-compatible source > GDPS. ERA5 in Time Machine. |
| visibility | Regional stack filtered to NBM, HRRR, DWD MOSMIX, GFS-compatible source, ERA5 and CFS (estimated) |
| nearestStormBearing, nearestStormDistance | GFS-compatible source |
| feelsLike | NBM > GFS-compatible source > CFS (computed from its temperature, humidity, wind and solar radiation) |
| cape | NBM > HRRR > HRDPS > GDPS > GFS-compatible source > ERA5 |
| smoke | HRRR, with SILAM used for air-quality detail where applicable |
| fireIndex | Derived from temperature, humidity, and windSpeed |

### Air Quality

| Parameter | Priority |
| :--- | :--- |
| airQualityIndex | RDAQA > RAQDPS > SILAM |
| coConcentration | SILAM |
| no2Concentration | RDAQA > RAQDPS > SILAM |
| ozoneConcentration | RDAQA > RAQDPS > SILAM |
| so2Concentration | RDAQA > RAQDPS > SILAM |
| pm10 | RDAQA > RAQDPS > SILAM |
| pm25 | RDAQA > RAQDPS > SILAM |

RDAQA is an analysis, so it only supplies the past hours it has analysed, and `currently` only when its newest hour is at most 3 hours old. Forecast hours come from RAQDPS and SILAM.

## Data Pipeline

### Trigger
Forecasts are saved from NOAA onto the [AWS Public Cloud](https://registry.opendata.aws/collab/noaa/) into buckets for the [HRRR](https://registry.opendata.aws/noaa-hrrr-pds/), [GFS](https://registry.opendata.aws/noaa-gfs-bdp-pds/), [GEFS](https://registry.opendata.aws/noaa-gefs/), [RTMA-RU](https://registry.opendata.aws/noaa-rtma/) and [ECMWF IFS](https://registry.opendata.aws/ecmwf-forecasts/) models. Since there isn't a good way to trigger processing tasks based on new files in these public buckets, the ingest system runs each model's ingest on a fixed schedule (Kubernetes CronJobs), with the timings shown in the table below. These are the times each ingest checks for new data, not the times the data is posted. Each check takes the newest complete run, so a run that posts late is picked up at a later check, and the actual delay can be longer than shown.

| Model                | Run Times (UTC) | Delay | Check Times (UTC)    |
|----------------------|-----------------|-------|-----------------------|
| GFS                  | 0,6,12,18       | 5:00  | 5, 6, 7, 11, 12, 13, 17, 18, 19, 23, 0, 1 |
| GEFS                 | 0,6,12,18       | 7:00  | 7, 8, 9, 13, 14, 15, 19, 20, 21, 1, 2, 3 |
| NBM                  | 0-23            | 0:58  | :58 every hour |
| HRRR- 48h            | 0,6,12,18       | 2:30  | 2:30, 3:30, 4:30, 8:30, 9:30, 10:30, 14:30, 15:30, 16:30, 20:30, 21:30, 22:30 |
| HRRR- 18h/ SubHourly | 0-23            | 1:45  | 1:45-00:45        	 |
| RTMA-RU              | 0-23            | 0:25  | :25,:40,:55,:10       |
| RTMA                 | 0-23            | 0:55  | :55 every hour        |
| URMA                 | 0-23            | About 7:15 | :15 every hour |
| RRFS - SubHourly     | 0-23            | Varies | :50 every hour |
| RRFS - 18h (CONUS)   | 0,3,6,9,12,15,18,21 | Varies | :50 every hour |
| RRFS - 84h (CONUS and North America) | 0,6,12,18       | Varies | :20 every hour |
| ECMWF IFS            | 0,12            | 10:30 | 10:30, 12:30, 22:30, 0:30 |
| DWD MOSMIX           | 0-23            | 1:00  | 1:00-0:00             |
| HRDPS                | 0,6,12,18       | 4:00  | 4, 5, 6, 10, 11, 12, 16, 17, 18, 22, 23, 0 |
| REPS                 | 0,6,12,18       | 4:00  | 4, 5, 6, 10, 11, 12, 16, 17, 18, 22, 23, 0 |
| GDPS                 | 0,12            | 5:00  | 5, 6, 7, 17, 18, 19 |
| GEPS                 | 0,12            | 7:00  | 7, 8, 9, 19, 20, 21 |
| ECMWF AIFS           | 0,6,12,18       | 8:00  | 8, 9, 10, 14, 15, 16, 20, 21, 22, 2, 3, 4 |
| AIGFS                | 0,6,12,18       | 5:00  | 5, 6, 7, 11, 12, 13, 17, 18, 19, 23, 0, 1 |
| AIGEFS               | 0,6,12,18       | 8:20  | 8:20, 9:20, 10:20, 14:20, 15:20, 16:20, 20:20, 21:20, 22:20, 2:20, 3:20, 4:20 |
| RAQDPS               | 0,12            | 4:15  | 4:15, 5:15, 6:15, 16:15, 17:15, 18:15 |
| RDAQA                | 0-23            | 0:50  | :50 every hour        |
| SILAM                | 0               | 38:00 | 14,19 (next day)      |
| LibreWXR             | 0-23            | 0:05  | every 10 minutes |
| CFS                  | 0               | 12:30 | 12:30,15:30           |

!!! info "Late runs"
    The delay is from the start of the run to the first check for it. Models that run every 6 or 12 hours are checked again one and two hours later (only after two hours for ECMWF IFS), and hourly models an hour later. A check that finds nothing new exits early.

!!! info "SILAM and CFS ingest"
    Both models have two ingests for the same run to catch late arriving files.

!!! info "RRFS ingest"
    RRFS runs post irregularly on AWS: some arrive hours late or not at all, and the ingests fall back to NOMADS. Each ingest checks hourly and takes the newest run whose last forecast hour has been posted, and checks that find nothing new exit early. NOAA currently only posts the 00, 06, 12 and 18 UTC runs for the North American domain, so its first 18 hours also come from those runs and update every 6 hours.
