# Items of Consideration
1. **Do not** use third party libraries in any form.
2. It is highly recommended that you write the app using Java
3. While the app is portrait only, be sure to handle all of the various sizes of
phones
4. The application calls openweathermap.org. You will need to read their
documentation to determine how to obtain a token to be used to call their

# API
5. The application does not need to get the location from the user or device.
Use Atlanta, GA as the location
Data Service
Getting the Current Weather
Here is the query to get the current weather from openweathermap.org
(http://api.openweathermap.org/data/2.5/weather?q=Atlanta,ga&units=imperial)
You will need to get an App ID for development from openweathermap.org. Visit
http://openweathermap.org/appid to create a free account
http://api.openweathermap.org/data/2.5/weather?q=Atlanta,ga&units=imperial&appid=123456

# Getting the 5 Day Forecast
1. Here is the query to get the 5 day forecast from openweathermap.org. Like the
current weather, you will need to use your App ID
http://api.openweathermap.org/data/2.5/forecast/daily?q=Atlanta,ga&units=imperial&cnt=5