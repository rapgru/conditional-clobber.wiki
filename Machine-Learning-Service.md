# ML Service Contract 1.0

Version of this contract: 1.0

## Decription

The ML Service shall 'calculate' a profound prediction of clothes for a given day with given weather conditions. Ideally this prediction is based on Machine Learning altough using ML isn't mandatory.

## Service Functions

### predictClothing

This service function resembles the main responsibility of this service. Its name is 'predictClothing', it takes one argument with type `DailyObj` and returns the type `Prediction`.

In code it shall be defined as:
```
function predictClothing(weather: DailyObj) { ... }
```
With return value conforming to the structure of `Prediction` type.

This service function must throw an error if the argument has the wrong data type!