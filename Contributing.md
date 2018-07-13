This page explains how to contribute to OpenCircuits.

# Get the code

See [How to fork a repo](https://help.github.com/articles/fork-a-repo/)



# Setup

## Installing

OpenCircuits uses [npm](https://www.npmjs.com/) to manage building and testing plugins.
Once installed, run:
`npm install`

To automate building, OpenCircuits uses a tool called [Gulp](https://gulpjs.com/)
Once installed you're all set up!

## Building

There are 2 main ways to build:
`gulp build`
and
`gulp build --release`

The first one builds in the project in developer mode which makes it much easier to debug.
The latter is the release build.

## Running

Both builds are outputted to `site/app/public/index.html`
Simply running that in your browser of choice and your local OpenCircuits should be there!

## Unit Tests

To build unit tests run
`gulp build --tests`
and to execute the tests run
`gulp test`



# Submitting your code

Make sure to follow our style guide (link coming soon).

Before submitting – always make sure to build and run unit tests (we won't merge any request that fails Travis CI)
