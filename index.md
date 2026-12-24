---
layout: splash
title: Pirate Weather
permalink: /
classes:
  - landing
  - wide
header:
  overlay_color: "#071521"
  overlay_filter: "0.18"
  actions:
    - label: "Get an API key"
      url: "https://pirate-weather.apiable.io/products/weatherdata/plans"
    - label: "Try the API"
      url: "https://docs.pirateweather.net/en/latest/TryItNow/"
    - label: "Read the docs"
      url: "https://docs.pirateweather.net/"
  caption: "Open source · Free for commercial use · Weather without the black box"
excerpt: >-
  Weather you can inspect, integrate, and trust. Pirate Weather turns public
  data into a fast, documented API with familiar Dark Sky-compatible responses
  and modern REST and MCP access.
feature_row_v3:
  - icon: "fas fa-satellite-dish"
    title: "Live radar"
    excerpt: "Add global radar to any web map, with the past two hours and a 90-minute forecast. Minute-by-minute precipitation now uses radar too."
    url: "https://docs.pirateweather.net/en/latest/API/radar/"
    btn_label: "Add radar to a map"
    btn_class: "btn--primary"
  - icon: "fas fa-bolt"
    title: "Lightning fast"
    excerpt: "A rebuilt data system typically answers a full forecast in less than 20 milliseconds, from servers in Europe and North America."
    url: "https://docs.pirateweather.net/en/latest/TryItNow/"
    btn_label: "Try it now"
    btn_class: "btn--primary"
  - icon: "fas fa-history"
    title: "Better historic data"
    excerpt: "Our own archive goes back to 1940 and updates daily. In the US, the last 10 days use NOAA's detailed 2.5 km analysis."
    url: "https://docs.pirateweather.net/en/latest/API/response-example/#time-machine-request"
    btn_label: "Explore historic data"
    btn_class: "btn--primary"
feature_row:
  - icon: "fas fa-code"
    title: "Familiar API"
    excerpt: "A practical Dark Sky-compatible JSON interface for existing applications and new integrations, with readable text summaries available in any supported language."
    url: "https://docs.pirateweather.net/en/latest/API/"
    btn_label: "Explore the API"
    btn_class: "btn--primary"
  - icon: "fas fa-globe"
    title: "Global Coverage"
    excerpt: "More than 20 models from NOAA, ECMWF, Environment Canada, DWD, and FMI provide broad coverage with local detail where available."
    url: "https://docs.pirateweather.net/en/latest/DataSources/"
    btn_label: "View data sources"
    btn_class: "btn--primary"
  - icon: "fas fa-cloud"
    title: "Built to scale"
    excerpt: "Hosted infrastructure provides dependable access for apps, dashboards, automations, and community projects."
    url: "https://status.pirateweather.net/"
    btn_label: "Check status"
    btn_class: "btn--primary"
  - icon: "fas fa-users"
    title: "Community driven"
    excerpt: "Development is guided by real-world use cases, public discussion, bug reports, and contributions from the community."
    url: "https://github.com/Pirate-Weather/pirate-weather-code/issues"
    btn_label: "Report an issue"
    btn_class: "btn--primary"
  - icon: "fas fa-robot"
    title: "AI ready"
    excerpt: "Optionally include NOAA AIGFS/AIGEFS or ECMWF AIFS machine-learning guidance alongside established numerical weather models."
    url: "https://docs.pirateweather.net/en/latest/DataSources/#aigfs-aigefs"
    btn_label: "Explore AI models"
    btn_class: "btn--primary"
  - icon: "fas fa-calendar-alt"
    title: "Seasonal outlook"
    excerpt: "Ask for any day up to six months ahead, in the same format as a regular forecast. Long-range results show the trend, not a daily forecast."
    url: "https://docs.pirateweather.net/en/latest/API/#time"
    btn_label: "Look ahead"
    btn_class: "btn--primary"
feature_row_mcp:
  - image_path: https://raw.githubusercontent.com/Pirate-Weather/pirateweather/main/docs/images/pw_favicon.png
    image_caption: "REST and MCP access from one weather platform"
    alt: "Pirate Weather logo"
    title: "Weather data for developers—and agents"
    excerpt: >-
      Use Pirate Weather through the REST API or connect applications and AI
      agents to the hosted MCP server. Forecast, current, hourly, minutely,
      daily, alert, historical, summary, and subscription tools are available
      through a remote streamable HTTP endpoint.
    url: "https://docs.pirateweather.net/en/latest/#mcp-server"
    btn_label: "Connect the MCP server"
    btn_class: "btn--primary"
feature_row_ecosystem:
  - title: "MerrySky"
    excerpt: "A clean, Dark Sky-style forecast experience for the web."
    url: "https://merrysky.net/"
    btn_label: "Visit MerrySky"
    btn_class: "btn--inverse"
  - title: "Breezy Weather"
    excerpt: "A feature-rich, open-source Android weather application."
    url: "https://github.com/breezy-weather/breezy-weather"
    btn_label: "View project"
    btn_class: "btn--inverse"
  - title: "Weathergraph"
    excerpt: "Graphical forecasts for iPhone, iPad, Apple Watch, and Mac."
    url: "https://weathergraph.app/"
    btn_label: "Visit Weathergraph"
    btn_class: "btn--inverse"
  - title: "Home Assistant"
    excerpt: "A Dark Sky-compatible custom integration for Home Assistant, available through HACS."
    url: "https://github.com/Pirate-Weather/pirate-weather-ha"
    btn_label: "View integration"
    btn_class: "btn--inverse"
---

<div class="pw-proof" aria-label="Pirate Weather platform highlights">
  <div><strong>REST API</strong><span>Forecast and historical weather</span></div>
  <div><strong>MCP Server</strong><span>Tools for applications and agents</span></div>
  <div><strong>10,000</strong><span>Free calls each month, commercial use included</span></div>
  <div><strong>Open Source</strong><span>Run locally or use our cloud endpoint</span></div>
</div>

<section id="v3" class="pw-section">
  <p class="pw-kicker">New in version 3</p>
  <h2>Live radar, faster forecasts, better history.</h2>
  <p class="pw-lede">Version 3 rebuilds how Pirate Weather stores and serves its data. It is live now for every API key, with the same address and format.</p>
</section>

{% include feature_row id="feature_row_v3" %}

<figure class="pw-radar">
  <img src="{{ '/assets/images/radar-north-america.webp' | relative_url }}" alt="Radar map of North America, with a band of heavy rain along the east coast and snow around the Great Lakes" width="1600" height="900" loading="lazy">
  <figcaption>Pirate Weather radar over North America, December 24, 2026. Radar by <a href="https://librewxr.net">LibreWXR</a>.</figcaption>
</figure>

<p class="pw-lede">Version 3 also adds lightning, hourly air quality for Canada and the US, and forecasts for any day up to six months ahead. See <a href="https://docs.pirateweather.net/en/latest/changelog/">everything that changed</a>.</p>

<section id="features" class="pw-section">
  <p class="pw-kicker">Built for practical integration</p>
  <h2>A weather API that shows its work.</h2>
  <p class="pw-lede">Pirate Weather combines a familiar developer experience with global model coverage, optional AI-based guidance, historical data, and community-led improvement.</p>
</section>

{% include feature_row %}

<section class="pw-code-showcase" aria-label="Example Pirate Weather API request">
  <div>
    <p class="pw-kicker">Straightforward by design</p>
    <h2>One request. A complete forecast.</h2>
    <p>Request current conditions, minute-by-minute precipitation, hourly and daily forecasts, and active weather alerts through a predictable JSON response.</p>
    <a href="https://docs.pirateweather.net/en/latest/TryItNow/" class="btn btn--primary">Make a test request</a>
  </div>
  <pre><code>GET /forecast/&lt;API_KEY&gt;/45.42,-75.69

{
  "timezone": "America/Toronto",
  "currently": {
    "summary": "Partly Cloudy",
    "temperature": 23.4,
    "windSpeed": 11.2
  },
  "minutely": {
    "summary": "Rain starting in 15 minutes.",
    "data": [ ... ]
  },
  "hourly": { ... },
  "daily": { ... },
  "alerts": [
    {
      "title": "Rainfall Warning",
      "severity": "warning",
      "description": "Heavy rain is expected."
    }
  ]
}</code></pre>
</section>

<section id="mcp" class="pw-section pw-section--accent">
{% include feature_row id="feature_row_mcp" type="left" %}
<div class="pw-endpoint"><code>https://mcp.pirateweather.net/mcp?apikey=&lt;APIKEY&gt;</code></div>
</section>

<section id="ecosystem" class="pw-section">
  <p class="pw-kicker">A growing ecosystem</p>
  <h2>Powering weather apps, dashboards, and automations.</h2>
  <p class="pw-lede">Pirate Weather already supports projects across mobile, desktop, browser extensions, Home Assistant, and custom workflows.</p>
  <p class="pw-lede">The service has been featured by the <a href="https://aws.amazon.com/blogs/publicsector/making-weather-forecasts-accessible-serverless-infrastructure-open-data-aws/">AWS Public Sector Blog</a>, <a href="https://tldr.tech/tech/2023-01-11">TLDR</a>, <a href="https://boingboing.net/2023/01/10/pirate-weather-api-has-more-features.html">Boing Boing</a>, and the <a href="https://news.ycombinator.com/item?id=34329988">Hacker News community</a>.</p>
</section>

{% include feature_row id="feature_row_ecosystem" %}

<section id="commercial-use" class="pw-section">
  <p class="pw-kicker">Commercial use</p>
  <h2>Yes, you can use it in your product.</h2>
  <p class="pw-lede">Data from the Pirate Weather API is free to use in commercial apps, websites, products, and services, on the free plan or a paid one. You don't need a separate license or permission.</p>
  <p class="pw-lede">Many of the agencies behind the data ask for credit, so please name your <a href="https://docs.pirateweather.net/en/latest/DataSources/">data sources</a> where you can. If you run or modify the API's source code yourself, its <a href="https://github.com/Pirate-Weather/pirate-weather-code/blob/main/LICENSE">AGPL license</a> applies.</p>
</section>

<section class="pw-final-cta">
  <p class="pw-kicker">Start building</p>
  <h2>Open weather data with familiar interfaces.</h2>
  <p>Build with the hosted API, review the source, or support the project with a paid subscription.</p>
  <p>
    <a href="https://pirate-weather.apiable.io/products/weatherdata/plans" class="btn btn--primary btn--large">Create an API key</a>
    <a href="https://github.com/Pirate-Weather/pirate-weather-code" class="btn btn--inverse btn--large">View the source</a>
  </p>
</section>