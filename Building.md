# Building

Building your project is very simple:

### To quickly build everything initially, run:

`npm run build:all`


### For changes to any TypeScript files, run:

`npm run build`


### For changes to any Go/Template files, run:

`npm run build:go`

_Note: when changing Go code, you have to restart the OpenCircuits server after running the above command_

And that's it! All the files are then put into the directory's 'build' folder.


### For changes to any SCSS, run:

`npm run build:css`


## Watching
For making frequent changes to parts of the codebase it becomes very useful to build automatically when code is changes

To do this simply run:

`npm run watch:ts` for Typescript changes

`npm run watch:css` for SCSS changes

or

`npm run watch:all` for all changes

[Next](https://github.com/OpenCircuits/OpenCircuits/wiki/Running)