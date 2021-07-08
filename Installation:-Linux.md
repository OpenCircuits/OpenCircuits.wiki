# Installing

Note: before installing new packages, make sure your current packages are up-to-date to avoid conflicts.

## NPM

OpenCircuits uses [npm](https://www.npmjs.com/) to manage building and testing with dependencies.

* For Ubuntu, type `sudo apt-get install nodejs`

* For Fedora, type `sudo dnf install nodejs`

* For Arch-based distributions, install the `npm` package from the `community` repository.

* For gLinux, you must first install NVM (Node Version Manager) via  
`curl -o- https://raw.githubusercontent.com/creationix/nvm/v0.33.11/install.sh | bash`  
Make sure this works by doing `nvm --version`  
Then do `nvm install node` and you should be all set up!

Sometimes the version of `npm` in the package managers will be too old.  Update this by running `sudo npm install -g npm`

After installing, verify that it works by typing `npm --version`


## Go

OpenCircuits' backend is currently written in Golang.

To install, follow the instructions [here](https://golang.org/doc/install#tarball)

After installing, verify that it works by typing `go version`

[Next](https://github.com/OpenCircuits/OpenCircuits/wiki/Installation)
