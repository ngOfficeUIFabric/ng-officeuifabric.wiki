This describes the guidelines developers should follow when making contributions to this repo.

## Development Tasks

Gulp is used to automate some test and style checks within this repo. To view a list of all the tasks available, run the following from the root of the repo:

```bash
$ gulp
```

Refer to the `gulpfile.js` for a description of each task as each is commented with [jsdoc](http://usejsdoc.org/) descriptions.

## Commit Messages

Do your best to factor commits appropriately, i.e not too large with unrelated things in the same commit, and not too small with the same small change applied N times in N different commits. If there was some accidental reformatting or whitespace changes during the course of your commits, please rebase them away before submitting the PR.

We follow a strict commit message format guideline. This is to ensure each commit is quickl & easily understood and will facilitate the automatic generation of a good changelog.

> details todo

## Versioning

We use [semver](http://semver.org/) for versioning with one exception: the goal is to march to 1.0.0 which means this project has complete component & theming coverage with the Office UI Fabric 1.0.0 release.

With each new component, we'll bump the minor version and with each bug fix / patch we'll bump the patch version.

## Coding Style

All code must pass the [JSHint](http://www.jshint.com) & [JSCS](http://jscs.info) rules defined in this project which are defined in the following config files:

- JSHint Settings: `.jshintrc`
- JSCS Settings: `.jscsrc`

Check all source files to ensure they meet these guidelines using the provided gulp task **vet**:

```
$ gulp vet
```

While coding, you can automatically run this using the **autovet** task:

```
$ gulp autovet
```

To simplify the task of formatting your code, you can use the **JSCS** NPM CLI provided in the developer dependencies. This does not do all code fixes, just the things that can be automatically fixed by the JSCS CLI:

```
$ node_modules/jscs/bin/jscs [path-to-js-files] --fix
```

You can also pass multiple files in using the following:

```
$ node_modules/jscs/bin/jscs test/taskpane/*.js --fix
```

## Documentation

- All non-trival functions should have a [jsdoc](http://usejsdoc.org/) description