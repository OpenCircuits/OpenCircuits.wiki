# Installing

Note: before installing new packages, make sure your current packages are up-to-date to avoid conflicts.

## NPM

OpenCircuits uses [npm](https://www.npmjs.com/) to manage building and testing with dependencies.

* For Ubuntu, type `sudo apt-get install nodejs`

* For Arch-based distributions, install the `npm` package from the `community` repository.

* For gLinux, you must first install NVM (Node Version Manager) via  
`curl -o- https://raw.githubusercontent.com/creationix/nvm/v0.33.11/install.sh | bash`  
Make sure this works by doing `nvm --version`  
Then do `nvm install node` and you should be all set up!

After installing, verify that it works by typing `npm --version`

## PHP + SQLite

OpenCircuits' backend is currently written in PHP, and our DB languages is SQLite.

For Ubuntu, type `sudo apt-get install php php-sqlite3`

For Arch-based distributions, install the `php` and `php-sqlite` packages from the `extra` repository and uncomment the following lines in `/etc/php/php.ini`:

```
extension=pdo_sqlite
extension=sqlite3
```

After installing, verify that it works by typing `php --version`