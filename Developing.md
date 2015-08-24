> [Wiki](Home) ▸ ** Developing**

## Setup
Prerequisites:

* closure-compiler (`$ brew install closure-compiler`)

First, install the development dependencies:

```shell
$ npm install
```

Then, try running the tests:

```shell
$ npm test
```

## Development

As you make changes you may find it useful to have everything automatically
compiled and ready to test interactively in the browser. You can do that using
`script/develop`:

```shell
$ ./script/develop
```

That will run the tests in PhantomJS whenever files are changed. You can run
the tests in other browsers by opening http://localhost:9876/.
