# Module General

Real module name: `general`

## Weather Forecast

The weather forecast is based on informations from the DarkSky API. The following describes how the data gets stored in Vuex states.
 
There are a few things to note first:
* The given time is based on the Unix time.
* If the precipitation percentage is 0, there will be no precipitation type, so it will be undefined.
* A midday object consists of the 12th element of the "hourly" array.
* A daily object consists of the first element of the "daily" array.
* The raw object contains the full DarkSky Response

Root:
```javascript
weather: {
  current: CurrentObj,
  midday: MiddayObj,
  daily: DailyObj,
  raw: JSON
}
```

CurrentObj:
```javascript
{
  time: Number,
  summary: String,
  temperature: Number,
  windSpeed: Number,
  precipIntensity: Number,
  precipPercentage: Number,
  precipType: String,
  icon: String,
  nearestStorm: Number
}
```

MiddayObj:
```javascript
{
  time: Number,
  summary: String,
  temperature: Number,
  windSpeed: Number,
  precipIntensity: Number,
  precipPercentage: Number,
  precipType: String,
  icon: String,
  cloudCover: Number
}
```

DailyObj:
```javascript
{
  time: Number,
  summary: String,
  temperatureHigh: Number,
  temperatureHighTime: Number,
  temperatureLow: Number,
  temperatureLowTime: Number,
  windSpeed: Number,
  precipIntensity: Number,
  precipPercentage: Number,
  precipType: String,
  icon: String
}
```
# Prediction

## Current Prediction

Root:
```javascript
currentPrediction: {
  avatar: Avatar,
  clothes: [Clothing]
}
```

Avatar:
```javascript
{
  gender: "male" | "female",
  hair: String (name of hair svg),
  skin: String
}
```

Clothing:
```javascript
{
  name: String
}
```

## Rendered Picture

This state contains a rendered svg picture as 

Root:
```javascript
renderedPicture: {
  svg: String
}
```

