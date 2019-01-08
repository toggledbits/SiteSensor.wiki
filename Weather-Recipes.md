**NOTE: The wiki word-wraps, so some recipe values shown below may be split across several lines, but they should not be configured that way. Any text** `that is formatted like this` **should be entered unbroken, on a single line, without CR/LFs.**

# OpenWeatherMap

Many weather services have converted to subscription models for their APIs, so the old Vera plugins for WeatherUnderground and others now no longer work without sign-up and monthly payment to their data sources. But OpenWeatherMap.org is still free, and you can use SiteSensor to get the current weather conditions in your area. You will need to sign up to get an "APPID" (which is basically an API key), but it's free.

* Request URL: `http://api.openweathermap.org/data/2.5/weather?zip=your-ZIP-code&APPID=your-app-id`
* Request Headers: none
* Request Interval: `7200`
* Response Type: `JSON data`
* Response Trigger: `The result of an expression is true`
* Trip Expression: `response.cod == 200`
* Expression 1: `last(response.weather).main`
* Expression 2: `response.name`
* Expression 3: `round(response.main.temp * 9 / 5 - 459.97,1)`
* Expression 4: `response.main.humidity`
* Expression 5: `round(response.main.pressure * 0.029529988,2)`
* Re-Evaluate Expressions: `Only immediately after requests` (default)

Note that in expression 1, I've used the `last()` function, because response.weather is returned as an array. It only ever has one element that I've seen, so this construction quickly selects that element. There are unit conversions in expressions 3 and 5 from OpenWeatherMap.org's published units to common US units. Expression 3 converts temperature in degrees Kelvin to Fahrenheit, and expression 5 converts pressure in millibars to inches of mercury. One could also convert the response's temperature to Celsius using `response.temp - 273.15`.

In this example, I've set the query interval to every two hours (7200 seconds); you can use a shorter interval, but be aware of the query quota and your API agreement! 

# (US) National Weather Service Alerts and Warnings

You can [sign up for a free account at here.com](https://developer.here.com/plans) to get the "app_id" and "app_code" values for the request below.

* Request URL: `https://weather.api.here.com/weather/1.0/report.json?app_id=your-app-id&app_code=your-app-code&product=nws_alerts&zipcode=your-zip-code`
* Request Headers: none
* Request Interval: `1800` (or whatever)
* Request Timeout: `30` (default)
* Response Type: `JSON data`
* Trigger Type: `The result of an expression is TRUE`
* Trip Expression: `len(response.nwsAlerts.warning) > 0`
* Value Expression 1: `if(len(response.nwsAlerts.warning),response.nwsAlerts.warning[1].message,"No warnings")`
* Value Expression 2: `if(len(response.nwsAlerts.watch),response.nwsAlerts.watch[1].message,"No watch")`

The value expressions will contain the message of the first warning and watch, respectively. The SiteSensor device will also trip if there is more than one warning in effect for the location (good for notifications).

Currently, here.com's freemium account allows 250K requests per *month*, so in theory you could query every minute and be quite safe, but I don't recommend it--the data doesn't change that fast, usually, and you're just burning cycles. Keeping it >=600 seems reasonable (600 = 10 minutes, = 144 queries per day or just over 4,000 per month).

# Swedish National Weather

Note that the API used for this recipe is geographically limited and only works for locations in Sweden.

* Request URL: `https://opendata-download-metfcst.smhi.se/api/category/pmp3g/version/2/geotype/point/lon/16.158/lat/58.5812/data.json` (change the lat/lon as needed for your location)
* Request Headers: `none`
* Request Interval: `3600` (recommended, since the forecasts are hourly)
* Response type: `JSON data`
* Trigger type: `URL unreachable...`
* Trip Expression: none
* Value Expression 1: `first( select( response.timeSeries[1].parameters, "name", "t" ).values )`
* Value Expression 2: `first( select( response.timeSeries[1].parameters, "name", "r" ).values )`
* Value Expression 3: `first( select( response.timeSeries[1].parameters, "name", "wd" ).values )`
* Value Expression 4: `first( select( response.timeSeries[1].parameters, "name", "ws" ).values )`

This API returns forecasts for the next ten days--a lot of data. We are only using the first forecast (response.timeSeries[1]), which is for the current hour. The forecast data is in an array called *parameters*, hence that reference. Since the *parameters* data is an array of objects, we use the `select()` function to find the object in the array where the value of the *name* key is the parameter name we're interested in: "t" for temperature, "r" for humidity, "ws" for wind speed, "wd" for wind direction. All of the types available are [documented here](http://opendata.smhi.se/apidocs/metfcst/parameters.html). So the result of the `select()` function is the parameter object we want in the first time series (first forecast). The value of the parameter object is given by the API as an array of one element (not sure why; I haven't seen any responses with more than one element in this array), so we use the `first()` function to just fetch the first (and in this case only) element from that array, and we have our value.

The results are placed in the SiteSensor state variables (in service `urn:toggledbits-com:serviceId:SiteSensor1`) `Value1` (for temperature), `Value2` (for humidity), `Value3` (for wind direction), and `Value4` (for wind speed). You can access/respond to the variables from Reactor, Vera scene device triggers, Lua (e.g. `luup.variable_get( "urn:toggledbits-com:serviceId:SiteSensor1", "Value1", sensorDeviceNum )`) or other facilities that watch device state variables.
