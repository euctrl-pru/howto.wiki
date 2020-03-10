# Setup

## Packages

You need to have installed the following packages:
* blogdown
* bookdown
* tidyverse
* servr

## Options

You can override the project blogdown `options` in `<project root>.Rprofile` by defining them in your `~/Rprofile`, see [D1 section](https://bookdown.org/yihui/blogdown/more-global-options.html) in the [`blogdown` book](https://bookdown.org/yihui/blogdown/).

The project is setup to have the generated HTML file put in `../pru_website_hugo_public`, so in the folder `pru_website_hugo_public` one level up compared to the project folder. This makes your RStudio IDE much more responsive when the project is under version control and contains many many files (see [D1 section](https://bookdown.org/yihui/blogdown/more-global-options.html) in the `blogdown` book.)

# Workflow

## Serve your web site
1. In a `Git for Windows` terminal, go to the PRU website directory

    ```shell
    $ cd /c/repos/pru-portal
    ```

2.  Move to the directory where HTML files will be generated

    ```shell
    $ cd ../pru-portal-generated
    ```

3. Run a webserver

    ```shell
    $ Rscript -e 'servr::httd()'
    ```

## Edit your web site

Within RStudio create or edit Rmd/md files and once ready build the site (only modified files will be regenerated):

```R
> blogdown::build_site(local = TRUE)
```