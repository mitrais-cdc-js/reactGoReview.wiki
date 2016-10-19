We would love to see how **quality assurance** features and tools included in this framework. Let's see this out.

## Unit Test
This framework include some tool that will help you do unit test both of backend and frontend. They include:
* [karma](https://karma-runner.github.io/1.0/index.html) : javascript test runner
* [jsdom](https://github.com/tmpvar/jsdom) : test environment
* [mocha](https://mochajs.org/) : javascript test framework
* [sinon](http://sinonjs.org/) : test spy and mock
* [enzyme](https://github.com/airbnb/enzyme) : javascript testing utility for React

how to run the test? simply run this below command.
```bash
# Run test once
npm test

# Run in watch mode
npm test:watch
```

Reducers
Components (Enzyme)
Synchronous and Asynchronous Actions

## End-to-End Test
_Soon..._

## Code Coverage
Unfortunately, this framework does not include any tool or method to check the code coverage.

## Lint
Lint can help you write better code by check your code to prevent silly mistake that cause error. This framework include `ESLint` out of the box. They also provide initial `.eslintrc` configuration file which is include several rules there. To lint the source code just run `npm run lint` from your terminal / cmd.
