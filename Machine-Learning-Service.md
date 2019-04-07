# Decription

The ML Service shall 'calculate' a profound prediction of clothes for a given day with given weather conditions.

# Service Functions

## predictClothing

This service function resembles the main responsibility of this service. Its name is 'predictClothing', it takes one argument with type `DailyObj` and returns the type `Prediction`.

In code it shall be defined as:
```
function predictClothing(weather: DailyObj) { ... }
```
With return value conforming to the structure of `Prediction` type.