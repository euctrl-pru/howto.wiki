> [Wiki](Home) ▸ **Tools Installation and Setup (For R)**

* [Prerequisites](#prerequisites)
   - [Environment variables](#environment-variable)
* [Pre-installed tools and Configuration](#pre-installed-tools-and-configuration)
   - [Checks](#checks)
* [Packages](#packages)
   - [Useful packages](#useful-packages)
      * TinyTex
      * renv
      * [ROracle](#roracle)
   - [Other packages](#other-packages)
   - [Installation from source](#installation-from-source)
* [Customization](#customization)
* [NEST](#nest)


## Prerequisites
### Developing on your computer
Your computer has likely been activated with the default windows group policy applied. This should be changed to the Windows group policy "SP GG AppLocker ER Dev PC" if you are planning to program in R or Python. Please see that Rainer Koelle agrees with the elevation of group policy to enable you to program. If so please request the following to the IT support team either through [mail](mailto:IT.ServiceDesk@eurocontrol.int): 

>Dear IT Service Desk, 
>
>Given my work requirements the currently applied group policy (default) to my provided laptop is inadequate and I cannot fulfill my business requirements. I would like to request to change my group policy to SP GG AppLocker ER Dev PC (similarly as has been done for Quinten Goens, see ticket RITM0160163). 
> 
> The business reason: As a (data) analyst at DECMA/AIU/OPS I will be developing code in R, Python and SQL which perform the following purposes: Data processing, data cleaning, data visualizations, reporting, … To do this I will need to have a developer profile as I will need to be able to run these codes and use the necessary libraries. Please make a ticket for this to enable this. 
> 
> Kind regards, 
>
> Your name 

### Environment Variables

Find the panel where to [edit the environment variable](https://github.com/euctrl-pru/dotfiles/wiki/PATH-setup#findeditenv)
Set or append to them as follows:

* Set your proxy password in environment variable `HTTP_PROXY_PASSWORD`
   - Note: if you use special characters in your password (#, $, @, !, etc.), you may have to percent-encode it. To percent-encode your password, replace the special character by the correspondent code. A full list of percent-encoded special characters can be found [here](https://en.wikipedia.org/wiki/Percent-encoding). For example, Password123! becomes Password123%21 ; #Password123 becomes %23Password123 ; Password@123 becomes Password%40123 ; etc.

* **If you do not have special characters in your password** (#, $, @, !, etc.): (Eventually create and) Set the following environment variables in order for R and unix tools to pick proxy settings up:

   - `HTTP_PROXY` to `http://inputyourusername:%HTTP_PROXY_PASSWORD%@pac.eurocontrol.int:9512`
   -  `HTTPS_PROXY` (**Note**: `http://`) to `http://inputyourusername:%HTTP_PROXY_PASSWORD%@pac.eurocontrol.int:9512`
* **If you do have special characters in your password** (#, $, @, !, etc.): (Eventually create and) Set the following environment variables in order for R and unix tools to pick proxy settings up (remember to input your percent-encoded password directly into the `http_proxy` and into `https_proxy`:

   - `HTTP_PROXY` to `http://inputyourusername:inputyourpercentencodedpasswordhere@pac.eurocontrol.int:9512`
   -  `HTTPS_PROXY` (**Note**: `http://`) to `http://inputyourusername:inputyourpercentencodedpasswordhere@pac.eurocontrol.int:9512`
* Set `R_VERSION` to the major.minor version of R installed by IT, i.e. `R-3.6` if R version is `R-3.6.3` (and **change it whenever we will ask for an upgrade**)
* Set `R_LIBS_USER` to
   - `C:\Users\<user>\dev\R\win-library\<R major version>.<R minor version>`  (eventually create the relevant folder: `3.6` for R-3.6.z, `4.0` for R-4.0.z)
* (if you want to use R from Git Bash terminal) add `C:\Program Files\R\R-4.2.0\bin` to your `Path` environment variable.

The following is needed only if you are going to compile `ROracle`, otherwise ask Enrico for a pre-compiled zip.
* Append to `Path` (create it if it does not exist)
   - the result of `shortPathName("C:/Program Files/Rtools/bin")` with one single `\`, i.e. `C:\PROGRA~1\Rtools\bin\`
   - the result of `shortPathName("C:/Program Files/Rtools/mingw_64/bin")` with one single `\`, i.e.  `C:\PROGRA~1\Rtools\mingw_64\bin`
* Set `OCI_LIB64` to the result of `shortPathName("C:/Program Files/instantclient_12_2")` with one single `\`, i.e. `C:\PROGRA~1\INSTAN~1`


## Pre-installed tools and Configuration ##

IT Help Desk should have already pushed the following tools on your machine:

* [git](https://gitforwindows.org/)
  If `Startup` --> `All Programs` --> `Git` --> `Git Bash` triggers a new window that closes immediately, then
  - pin it to Startup
  - Right-click / Properties the pinned `Git Bash` and change `Target:` from
    
    > "C:\Program Files\Git\git-bash.exe" --cd-to-home
    
    to 
    
    > "C:\Program Files\Git\bin\bash.exe" --cd-to-home --login -i
* [R](https://www.r-project.org/) and [RStudio Desktop](https://www.rstudio.com/products/rstudio/)


* [Oracle SDK](https://www.oracle.com/technetwork/database/database-technologies/instant-client/overview/index.html): Via `IT Portal` / `IT Request` / `Software Installation` ask to install `Oracle Instant Client and SDK`.
Once done set `OCI_LIB64` environment variable to the result of `shortPathName("C:/Program Files/instantclient_12_2")` with one single `\`, i.e. `C:\PROGRA~1\INSTAN~1`

Also you should have the right AppBlocker configuration, i.e. no issues when running R packages installed on `C\Users\%USERNAME%\dev\R\win-library\3.5`. See tests from [Useful Packages](#useful-packages).

### Checks

* make sure Rtools is installed by IT and can be found by R/RStudio, execute in the R (eventually install `pkgbuild`):

```
> install.packages("pkgbuild")
> pkgbuild::find_rtools(debug =TRUE)
Scanning R CMD config CC...
cc_path: C:/PROGRA~1/Rtools/mingw_64/bin/gcc 
install_path: C:/PROGRA~1/Rtools 
VERSION.txt
Rtools version 3.5.0.4 
Found compatible gcc from R CMD config CC
[1] TRUE
```

If this returns an error message, make sure IT has whitelisted the dev folder `C:\Users\<username>\dev`.

As per instruction in the [Rtools page (for MS Windows)](https://cran.r-project.org/bin/windows/Rtools/), with IT installation we should have Rtools in the PATH and BIN_PREF correctly setup, so the following should work:

```
Sys.which("make")
install.packages("jsonlite", type = "source")
```

## Packages

### Useful packages

#### The [`tinytex`](https://yihui.name/tinytex/) and TeX/LaTeX
* Install the `tinytex` R package, from R/Rstudio console execute:
   ```r
   > install.packages("tinytex")
   ```

* Install the TeXLive as prebuilt by Yihui Xie (we cannot use `tinytex::install_tinytex()` because it will end up in `C:\Users\<username>\AppData\Roaming` from which we do not have execution rights):
   - download the [binary build zip file](https://yihui.org/tinytex/TinyTeX.zip)
   - unzip it in your `dev` folder, i.e. `C:\Users\<username>\dev`
   - add the path above, ie.e `C:\Users\<username>\dev\TinyTeX\bin\win32` to your [PATH environment variable](https://github.com/euctrl-pru/dotfiles/wiki/PATH-setup#findeditenv)
   - close and restart RStudio
   - verify
     ```r
     > tinytex::tinytex_root()
     [1] "C:\\Users\\username\\dev\\TinyTeX"
     ```
   - test it, create an RMarkdown document from one of the templates.
     Compile and test different outputs, i.e. HTML and PDF.
     1. create a new `temp` folder in the R library (`C:\Users\<user id>\dev\R\win-library\4.0\temp`)
     1. create a new environment variable `TMPDIR`, set to `C:\Users\<user id>\dev\R\win-library\4.0\temp`
     1. set the correct temp folder in R (use 3.5, 3.6, 4.0 see above installation) and pass it to `install.packages`:
        ```r
        > configure.vars="TMPDIR=C:/Users/<user id>/dev/R/win-library/4.0/temp"
        ```
#### The [`tidyverse`](https://www.tidyverse.org/) ecosystems
The [`tidyverse`]() package includes a collection of R packages, among them
* [`dplyr`](https://dplyr.tidyverse.org/),  for data manipulation
* [`ggplot2`](https://ggplot2.tidyverse.org/), for data visualisation
* [`readr`](https://readr.tidyverse.org/), for data import
* [`purrr`](https://purrr.tidyverse.org/), for functional programming
* [`stringr`](https://stringr.tidyverse.org/), for strings manipulation
* [`lubridate`](https://lubridate.tidyverse.org/), for date/times/periods manipulation
* ... and more
as described [here](https://github.com/tidyverse/tidyverse).

Install all of them via

```r
> install.packages("tidyverse")
```

#### `renv`
The [`renv`]() package 
Let the cache location point to `C:\Users\<username>\dev\renv` via the environment variable `RENV_PATHS_ROOT`.

Also if you are using `renv` in a project you need to host it in a folder under your `C:\users\<username>\dev`,
for example `C:\users\<username>\dev\repos\my_project`.

#### ROracle
In order to be able to access our Oracle databases from R, you need to install the `ROracle` package.

The easiest way to install `ROracle` is to copy the `ROracle` folder in `G:\HQ\dgof-pru\Project\Staff folders\spi\R-4.x` (or `\\sky.corp.eurocontrol.int\DFSRoot\Public\Haren\db_connectivity` if you do not have access to `G:\...`) to where your `R_LIBS_USER` points to.
(**NOTE**: this is a pre-compiled version for R-4.x)

If you insist to compile from source, follow on.

It needs source code compilation, and here are the steps to install it:

* ROracle
  * From within RStudio
    * Check whether you development environment is ok:
      ```shell
      > system('g++ -v')
      Using built-in specs.
      COLLECT_GCC=C:\PROGRA~1\Rtools\mingw_64\bin\G__~1.EXE
      COLLECT_LTO_WRAPPER=C:/PROGRA~1/Rtools/mingw_64/bin/../libexec/gcc/x86_64-w64-mingw32/4.9.3/lto-wrapper.exe
      Target: x86_64-w64-mingw32
      Configured with: ../../../src/gcc-4.9.3/configure --host=x86_64-w64-mingw32 --build=x86_64-w64-mingw32 --target=x86_64-w64-mingw32 --prefix=/mingw64 --with-sysroot=/home/Jeroen/mingw-gcc-4.9.3/x86_64-493-posix-seh-rt_v3-s/mingw64 --with-gxx-include-dir=/mingw64/x86_64-w64-mingw32/include/c++ --enable-static --disable-shared --disable-multilib --enable-languages=c,c++,fortran,lto --enable-libstdcxx-time=yes --enable-threads=posix --enable-libgomp --enable-libatomic --enable-lto --enable-graphite --enable-checking=release --enable-fully-dynamic-string --enable-version-specific-runtime-libs --disable-isl-version-check --disable-cloog-version-check --disable-libstdcxx-pch --disable-libstdcxx-debug --enable-bootstrap --disable-rpath --disable-win32-registry --disable-nls --disable-werror --disable-symvers --with-gnu-as --with-gnu-ld --with-arch=nocona --with-tune=core2 --with-libiconv --with-system-zlib --with-gmp=/home/Jeroen/mingw-gcc-4.9.3/prerequisites/x86_64-w64-mingw32-static --with-mpfr=/home/Jeroen/mingw-gcc-4.9.3/prerequisites/x86_64-w64-mingw32-static --with-mpc=/home/Jeroen/mingw-gcc-4.9.3/prerequisites/x86_64-w64-mingw32-static --with-isl=/home/Jeroen/mingw-gcc-4.9.3/prerequisites/x86_64-w64-mingw32-static --with-cloog=/home/Jeroen/mingw-gcc-4.9.3/prerequisites/x86_64-w64-mingw32-static --enable-cloog-backend=isl --with-pkgversion='x86_64-posix-seh, Built by MinGW-W64 project' --with-bugurl=http://sourceforge.net/projects/mingw-w64 CFLAGS='-O2 -pipe -I/home/Jeroen/mingw-gcc-4.9.3/x86_64-493-posix-seh-rt_v3-s/mingw64/opt/include -I/home/Jeroen/mingw-gcc-4.9.3/prerequisites/x86_64-zlib-static/include -I/home/Jeroen/mingw-gcc-4.9.3/prerequisites/x86_64-w64-mingw32-static/include' CXXFLAGS='-O2 -pipe -I/home/Jeroen/mingw-gcc-4.9.3/x86_64-493-posix-seh-rt_v3-s/mingw64/opt/include -I/home/Jeroen/mingw-gcc-4.9.3/prerequisites/x86_64-zlib-static/include -I/home/Jeroen/mingw-gcc-4.9.3/prerequisites/x86_64-w64-mingw32-static/include' CPPFLAGS= LDFLAGS='-pipe -L/home/Jeroen/mingw-gcc-4.9.3/x86_64-493-posix-seh-rt_v3-s/mingw64/opt/lib -L/home/Jeroen/mingw-gcc-4.9.3/prerequisites/x86_64-zlib-static/lib -L/home/Jeroen/mingw-gcc-4.9.3/prerequisites/x86_64-w64-mingw32-static/lib '
      Thread model: posix
      gcc version 4.9.3 (x86_64-posix-seh, Built by MinGW-W64 project) 
      ```

      ```shell
      > system('where make')
      C:\Program Files\Rtools\bin\make.exe
      ```

    * Install the `devtools` package:

      ```shell
      > install.packages(c("devtools", "pkgbuild"))
      > library(devtools)
      > library(pkgbuild)
      > find_rtools()
      [1] TRUE
      ```

    * Install the `ROracle` package:

      ```shell
      > install.packages("ROracle")
      ```
      and test it:

      ```shell
      > library(ROracle)
      > drv <- dbDriver("Oracle")
      > con <- dbConnect(drv, "prutest", "youknowthepassword", dbname="porape5")
      > rs <- dbSendQuery(con, "select sysdate from dual")
      > fetch(rs)
                    SYSDATE
      1 2016-11-04 12:58:25
      ```

      and disconnect at the end:

      ```shell
      > dbDisconnect(con)
      ```


### Other packages
If you develop an R package you need the following tools (to be checked with IT Service Desk):
   * Ghostscript, qpdf and relevant ENV vars `R_GSCMD`, `R_QPDF`. See [this link](https://stat.ethz.ch/R-manual/R-devel/library/tools/html/compactPDF.html)

### Installation from source

When installing a package from source, it's possible that the installation fails when both 32 and 64-bit versions are intended to be installed. To overcome this, add `type = "source", INSTALL_opts = "--no-multiarch"` (e.g. `install.packages("stars", type = "source", INSTALL_opts = "--no-multiarch")`.

## Customization

Put the following in your `.Rprofile` (you can edit it via `usethis::edit_r_profile()`)
```{r}
.First <- function() {
  options(
    repos = c(CRAN = "https://cran.rstudio.com/"),
    keep.source = TRUE,
    keep.source.pkgs = TRUE,
    browserNLdisabled = TRUE,
    deparse.max.lines = 2,
    devtools.install.args = "--no-multiarch",
    # prompt
    prompt = "> ",
    # `continuee` prompt, a space is good for easy copy & paste
    continue = " "
    )
}
```

You can also copy the files from the [`dotfiles`](https://github.com/euctrl-pru/dotfiles) repo in your HOME directory in order to customize your command line experience (they are just about few Unix aliases).


## NEST

NEST has to be installed manually using your DDR2 account.

* Log in to DDR2 on https://ext.eurocontrol.int/ddr/
* Click on "Tools Download"
* Download the latest NEST version (e.g. Setup_NEST_1.6.0.exe)
* The installation file should be approved by IT so no problems should occur.