# Picture Renderer Service Contract 1.0

Version of this contract: 1.0

## Decription

The Picture Renderer Service shall render or rather combine multiple svg drawings of clothing parts, and return an image of a fully dressed person.

## Service Functions

### renderPrediction

This service function resembles the main responsibility of this service. Its name is `renderPrediction`, it takes one argument with type `Prediction` and returns the type `SVGImage`.

In code it shall be defined as:
```
function renderPrediction(prediction[]) { ... }
```
With return value conforming to the structure of `SVGImage` type. 
This service function must throw an error if the argument has the wrong data type!

The argument prediction consists of an array of strings. Every String is the name of an SVG file.
Note that SVG files are getting combined in the same sequence, as they are written into the array.
To avoid graphical bugs it is necessary to follow this order:

```
prediction = ['body', 'lowerbody', 'shoes', 'upperbody', 'gloves', 'jacket', 'hair', 'headgear'];
```

In the future there will also be a list of incompatible svgs. Combining these will definitely lead to graphical bugs.