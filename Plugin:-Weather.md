The weather plugin provides information about the current weather and can do forecasts. This information is collected using <openweathermap.org>. In order to use this you will need to get a [free API key](http://openweathermap.org/appid).

Short name: weather

# Commands

* weather: Displays the current weather in the provided city. If you don't provide a city it will use the default city. If multiple cities match the search term it will return results for each.
* forecast: Displays a 7-day forecast for the provided city. If you don't provide a city it will use the default city. If multiple cities match the search term it will return results for the first match.

# Configuration

* apitoken: The API key you requested from <openweathermap.org>
* defaultcity: The default city you wish to return results for
* units: What unit system you wish to use, *metric* or *imperial*. This defaults to metric.

```yaml
weather:
  apitoken: "API_TOKEN"
  defaultcity: "Melbourne,AU"
  units: "metric"
```