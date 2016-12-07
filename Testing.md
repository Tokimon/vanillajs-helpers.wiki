Tests are written with [Mocha](https://mochajs.org/)/[Chai](http://chaijs.com/)

## Prepare project for testing

To test the project download via GIT:

```
git pull https://github.com/Tokimon/vanillajs-helpers.git
```

Run the install:

```
npm install
```

## Running the tests

Run the test:

```
npm test
```

Since there are a lot of files to test the tests can be customized via CLI parameters:

- `--test/-t`: The name of the file(s) you want to execute (eg.`-t camelCase` => 'tests/camelCase.spec.js')
- `--root/-r`: The root path from where to find the 'tests' directory - choices limited
to `.` (project root) and `cjs` (ie. 'cjs' => 'cjs/tests')
- `--simple/-s`: Use the 'progress' reporter instead of the default 'spec'
- `--coverage/-c`: Activate coverage report (Istanbul)
- `--help/-h`: Show this description

### Test examples

*Running all tests*
```
npm test
```

*Running a specific tests*
```
npm test -- -t camelCase
```

*Running multiple tests*
```
npm test -- -t camelCase snakeCase
```

*Running with coverage report*
```
npm test -- -c

# With specific test
npm test -- -ct camelCase
```

*Running with the simple progress report*
```
npm test -- -s

# With specific test and coverage
npm test -- -sct camelCase
```

## Debugging

As the files are transpiled on the fly debugging can be a tad hard, so the `spec` task has been
included which compiles all the test files into the 'specs' folder. In that way you can inspect
the files as they are actually built at the time of testing:

```
npm run spec
```

**CLI parameters**

- `--root/-r`: Same as in [test](#running-the-tests) and it builds the CJS tests in the 'spec/cjs' directory.
- `--help/-h`: Show this description

### SPEC build examples

*Transpiled**
```
npm run spec
```

*CJS spec files*
```
npm run spec -- -r cjs
```

