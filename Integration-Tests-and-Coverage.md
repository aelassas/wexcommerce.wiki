Below are the instructions to run integration tests and build coverage report.

## Integration Tests

* Follow the steps regarding the API in [Run from Source](https://github.com/aelassas/wexcommerce/wiki/Run-from-Source) documentation
* To run the integration tests, run the following commands:
```
cd ./api
npm install
npm test
```

Integration tests are written in `./backend/__tests__/` folder.

## Coverage
Once you run integration tests, a coverage report is automatically built in:
```
./api/coverage
```

You can also view the coverage report on [coveralls](https://coveralls.io/github/aelassas/wexcommerce?branch=main) or [codecov](https://codecov.io/gh/aelassas/wexcommerce).