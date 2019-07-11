# Building

Building your project is very simple:

### If it is your first time building then run:

`npm install`


### For changes to any TypeScript files in site/public/ts, run:

`npm run build`


### For changes to any Go files in site/go or Template files in site/public/templates, run:

`npm run build:go`

Note: when changing Go code, you have to restart the OpenCircuits server after running the above command  

And that's it! All the files are then put into the directory's 'build' folder.