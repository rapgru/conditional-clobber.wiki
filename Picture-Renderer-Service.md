# Picture Renderer Service Contract 1.0

Version of this contract: 1.0

## Decription

The Picture Renderer Service shall render or rather combine multiple svg drawings of clothing parts, and return an image of a fully dressed person.

## Service Functions

### renderPrediction

This service function resembles the main responsibility of this service. Its name is `renderPrediction`, it takes one argument with type `Prediction` and returns the type `SVGImage`.

In code it shall be defined as:
```
function renderPrediction(prediction: Prediction) { ... }
```
With return value conforming to the structure of `SVGImage` type.

This service function must throw an error if the argument has the wrong data type!