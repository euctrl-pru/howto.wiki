> [Wiki](Home) ▸ **Rationale**

PRU portal (source and deployment) is based on the following principles:

* version control: because it useful, for our own safety and for collaboration
* use static generated site (do we really need any web server?)
* use of open source

We then decided to:

* use a static site generator: [Hugo](https://gohugo.io/) via
  [blogdown](https://bookdown.org/yihui/blogdown/) R package.
* sources hosted on [github](github.com)
  - one repository for the source, https://github.com/euctrl-pru/website
  - other repositories for things like common development environment settings, js libraries, ...
* use [Travis CI](https://travis-ci.org/) to build release commits and publish releases.
* hosting via [Netlify](https://netlify.com/)


## Rationale ##

1. Openess of our site even for our stakeholders
1. No need to go thru lengthy buying process
1. No expenses
1. Version control (yes!): we know what is out, who did push/change it (and why, probably).
1. github, Travis, Google Docs are reliable enough for our needs (and probably more
   than what we could ask internally)


## Advantages ##

* Git is very flexible, see this [tutorial](http://gitolite.com/gcs.html).
* GitHub tools are easy to use


## Drawbacks ##

* Social: there is on-going effort to use a public sharepoint
* Technical: will people be able to make the shift to version control?
