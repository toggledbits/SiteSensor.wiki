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

# Swedish National Weather

Note that this recipe only works for locations in Sweden.
