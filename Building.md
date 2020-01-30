# Building

Building your project is very simple:

### To quickly build everything initially, run:

`npm run build`

(*NOTE*: for windows, you need to use `npm run build-win`)

***

### For changes to any TypeScript files, run:

`npm run build:js`

***

### For changes to any Go/Template files, run:

`npm run build:go`

(*NOTE*: for windows, you need to use `npm run build:go-win`)


_Note: when changing Go code, you have to restart the OpenCircuits server after running the above command_

And that's it! All the files are then put into the directory's 'build' folder.


_**IF YOU RUN INTO `exec: "gcc": executable file not found in %PATH%` ON WINDOWS: [CLICK HERE](https://medium.com/@yaravind/go-sqlite-on-windows-f91ef2dacfe)**_

***

### For changes to any SCSS, run:

`npm run build:css`

***

## Watching
For making frequent changes to parts of the codebase it becomes very useful to build automatically when code is changes

To do this simply run:

`npm run watch:digital` for Digital Typescript changes or 

`npm run watch:analog` for Analog TypeScript changes

`npm run watch:css` for SCSS changes

or

`npm run watch` for all changes

[Next](https://github.com/OpenCircuits/OpenCircuits/wiki/Running)