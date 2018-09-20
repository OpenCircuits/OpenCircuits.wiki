# Installing


## NPM

OpenCircuits uses [npm](https://www.npmjs.com/) to manage building and testing with dependencies.

[Install npm here](https://www.npmjs.com/get-npm) and make sure it works by typing `npm --version` in the command prompt.

(Note: after installing it make sure to restart command prompt so that the command gets recognized)


## Gulp

To automate building, OpenCircuits uses a tool called [Gulp](https://gulpjs.com/)

To install just type `npm install gulp-cli -g` in the command prompt.


## PHP

OpenCircuits' backend is currently written in PHP.

To install first download a zip of the PHP binaries from [here](https://windows.php.net/download)

Extract the contents of the zip to a folder of your choosing (preferably a short path, i.e. `C:\PHP`)

Add the path to your PATH environment variables 

* Method 1: Command line

Run `setx path "C:\PHP;%path$"` (Use your specific folder for PHP)

* Method 2: Through Windows
1. Search environment variables in the start menu 
2. Click on the PATH variable under User Variables 
3. Click on edit 
4. Click 'add' 
5. Paste the path
6. Save

Restart command prompt and verify that it worked by typing `php --version`.


## SQLite

Our currently DB language is SQLite.

To get PHP to use the PDO extension for SQLite; first navigate to your PHP folder.

In the directory, create a new file called "php.ini" and add the following two lines to that file:

`extension_dir=.\ext`

`extension=php_pdo_sqlite.dll`

Verify that it worked by typing `php --ini` into the command prompt.

(Note: if it still does not work, put the absolute path of your extension directory in php.ini, i.e. `extension_dir="{YOUR_PHP_DIRECTORY_HERE}\ext"`)