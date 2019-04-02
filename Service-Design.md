This page explains the uniform design and the parts all services shall have.

Note: mind the difference between a _service function_ and a real function.

# General

Services must be executed parallely, outside the main GUI thread. Therefore **web workers** come in handy. For a detailed explanation of web workers see [this](https://developer.mozilla.org/en-US/docs/Web/API/Web_Workers_API/Using_web_workers).

For spawning and afterwards communicating with web workers one **must** use the webpack loader [`workerize-loader`](https://github.com/developit/workerize-loader). This must be done because the webapp is compiled with [`webpack`](https://github.com/webpack/webpack) and module loading as well as [`babel`](https://github.com/babel/babel) is required in workers / services.

# Parts / Specifications

Each Service needs to conform to several specifications and conventions.

**The first specification a service must fulfill is this page.**

## General Conventions

- Services are named `<something>.js` and placed into the project's [[project structure|Project Structure]] accordingly
- In a service file you can use module imports.
- Services are completely decoupled and have no dependencies<br>Example for a dependency: ServiceA needs the implementation of ServiceB to work correctly
- Services are developed in their own branches - according to the [[project structure|Project Structure]]

## Contract

Every service must implement a so-called **contract**. This contract is a specification in form of a document, that describes all _service functions_ a service exposes to the outside. Contracts can be considered a API-like specification.

A _service function_ has
- a name
- arguments with data types
- a return value with a data type
It can be executed by the service. Note that a _service function_ isn't a ready implementation. It's just the outline of an future implementation.

Contentwise, contracts are a list of _service functions_ with a specification of both arguments and return value for each _service function_. Expected and returned data types must also be declared for each _service function_. For larger data structures used across the whole application, a contract can point to a data structure/format defined in a additional specification.

A contract specification document **must** contain a document history.

### _Service Functions_ in Code

The base unit of contracts are _service functions_.

In real code functions of the service are plain, exported javascript functions in the worker's `.js` file. The [`workerize-loader`](https://github.com/developit/workerize-loader) automatically wraps these functions into a web worker and makes them callable from the main thread when importing the worker's `.js` file.

As Web Workers are asynchronous, the return value of a service function call from main is a promise, not the actual data. 
c automatically performs this wrapping.

A example `src/services/example/worker.js`, that counts for a given time when in the function `expensive` looks like the following:

```javascript
export function expensive(time) {
  let start = Date.now(),
      count = 0
  while (Date.now() - start < time) count++
  return count
}
```
In `main.js` it can be called like so:
```javascript
import example from 'workerize-loader!@/services/example/worker';
const inst = example();
inst.expensive(1000).then(count => console.log(`Ran ${count} loops`));
```

Both `async` and normal javascript functions processed by [`workerize-loader`](https://github.com/developit/workerize-loader) qualify as service functions

## Testing

Each service needs a basic unit test suite, which tests if the service fulfills its contract. Additionally, tests for the functionality of a service are wished-for.

Unit tests can be executed without any mocking as services are completely decoupled and have no dependencies.

## Calling Services

- Services mustn't be called from within a component
- They should ideally be called from vuex actions