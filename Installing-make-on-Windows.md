`make` command is not available on Windows out of the box. For it to work on Windows machines, you'll need to install MinGW.

The following is a tutorial taken from https://www.pascallandau.com/blog/structuring-the-docker-setup-for-php-projects/#install-make-on-windows-mingw

Set up `mingw-get`

* Instructions: http://www.mingw.org/wiki/getting_started#toc5
* Download: https://sourceforge.net/projects/mingw/files/Installer/mingw-get-setup.exe/download
* Install and add the `bin/` directory to `PATH` (shortcut `systempropertiesadvanced`). Notes:
  * Do not use an installation path that contains spaces!
  * The installation path can be different from your MinGW location
* Install `mingw32-make` via

```bash
mingw-get install mingw32-make
```

[[https://github.com/dingo-d/wordpress-docker/blob/master/.github/ISSUE_TEMPLATE/make-install.PNG|alt=Windows 10 terminal installation in powershell]]

  * create the file `bin/make` with the content

```bash
mingw32-make.exe $*
```

  * Note: Sometimes Windows won't recognize non-.exe files - so instead of `bin/make` you might need to name the file `bin/make.exe` (with the same content)

* Open a new shell and type `make`. The output should look something like this

```bash
$ make
mingw32-make: *** No targets specified and no makefile found.  Stop.
```

In case this doesn't work, just use `mingw32-make` to run `make` commands