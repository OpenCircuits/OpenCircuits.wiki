These pages explain how to install and setup OpenCircuits.

# Dependencies (do first)
**Make sure to install the necessary dependencies** [here](https://github.com/OpenCircuits/OpenCircuits/wiki/Dependencies)

## Installation
After that, the first step is to clone the repo into your GOPATH.  
(_your GOPATH can be found by running `go env` and look for your GOPATH._)

Then, navigate to your GOPATH and clone the repo using  
`git clone https://github.com/OpenCircuits/OpenCircuits ./src/github.com/OpenCircuits/OpenCircuits && cd ./src/github.com/OpenCircuits/OpenCircuits`

Finally, just execute:

`npm install`

and then

`npm run install:go`

And you're all done!

[Next](https://github.com/OpenCircuits/OpenCircuits/wiki/Building)