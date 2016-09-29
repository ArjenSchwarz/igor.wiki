The weather plugin provides information about the current weather and can do forecasts. This information is collected using <openweathermap.org>. In order to use this you will need to get a [free API key](http://openweathermap.org/appid).

It is possible to define a default city per channel.

Short name: weather

# Commands

* weather: Displays the current weather in the provided city. If you don't provide a city it will use the default city. If multiple cities match the search term it will return results for each.
* forecast: Displays a 7-day forecast for the provided city. If you don't provide a city it will use the default city. If multiple cities match the search term it will return results for the first match.

# Configuration

* apitoken: The API key you requested from <openweathermap.org>
* defaultcity: The default city you wish to return results for
* units: What unit system you wish to use, *metric* or *imperial*. This defaults to metric.
* channelcity: This optional array allows you to set the default city for specific channels. If this is set for a channel (using either the channel ID or channel name) it will override the global default city.

```yaml
weather:
  apitoken: "API_TOKEN"
  defaultcity: "Melbourne,AU"
  units: "metric"
  channelcity:
    random: "Amsterdam,NL"
```