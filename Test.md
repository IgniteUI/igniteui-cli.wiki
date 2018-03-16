<p align="right">Introduced in Ignite UI CLI <strong>v1.3.0</strong></p>

# ig test

## Overview

`ig test` executes the tests for the current project.

The command can be used for jQuery, Angular and React projects and it will run the corresponding testing setup. Each framework has a different test environment configured, based on the technology and the community preferences. 

## Arguments
<details>
  <summary>e2e</summary>
  <p>
    <code>e2e</code> <em>default value: false</em>
  </p>
  <p>
    The optional flag to use for executing end-to-end tests, where applicable.
  </p>
</details>

### Test environment and setup
Below is a schematic of what testing setup/libraries are used based on framework and project types.


| Framework | Test Setup                              | Tests Location |
| --------- | --------------------------------------- | -------------- |
| jQuery    | [Karma](https://karma-runner.github.io/2.0/index.html) and [QUnit](https://qunitjs.com/) setup. Currently there is an illustrative QUnit test. <details>Run unit tests via <code>ig test</code></details> | Runs all `.spec.js` files in `test` folder.
| Angular (igx-ts)| Includes default [Karma](https://karma-runner.github.io/2.0/index.html) and [Protractor](https://github.com/angular/protractor) setup. Run end-to-end testing when passing --e2e flag. Currently there is a test for each component, so when adding a component via [igniteui-cli](https://github.com/IgniteUI/igniteui-cli), it will come with it's test and it will be executed upon running `ig test`.<details>Run unit tests via <code>ig test</code><br/>Run e2e tests via <code>ig test --e2e</code></details>| Runs all `.spec.ts` files under `./src` folder. </br>All `.e2e-spec.ts` files under `e2e` folder.|
| Angular Wrappers (ig-ts)| Includes [Karma](https://karma-runner.github.io/2.0/index.html) ,  [Jasmine](https://jasmine.github.io/) and Webpack test setup. Currently there is a test for each component, so when adding a component via [igniteui-cli](https://github.com/IgniteUI/igniteui-cli), it will come with it's test and it will be executed upon running `ig test`. <details>Run unit tests via <code>ig test</code></details> | Runs all `.spec.ts` files under `./src` folder.|
| React     | Includes [Jest](https://facebook.github.io/jest/) and [Enzyme](https://github.com/airbnb/enzyme) test setup. Currently there are several general tests illustrating the use of ReactDOM and Enzyme.shallow. <details>Run unit tests via <code>ig test</code></details>| Runs all `.spec.js/jsx` and `.test.js/jsx` files under `__tests__` folder.|
