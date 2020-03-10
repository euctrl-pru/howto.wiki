> [Wiki](Home) ▸ [[Contributor Workflow]] ▸ **Local Testing**

Within your branch:

```shell
(201605-release-fixME) $ JEKYLL_ENV=development bundle exec jekyll serve --future --config _config.yml,_config_dev.yml
```

The two config files are concatenated and the second one, `_config_dev.yml`,
overwrites the `url:` and `baseurl:` properties from the first one,
`_config.yml` so your site can be tested at <http://localhost:4000>.

**Note**: your `_site` will have urls pointing to `localhost`. This is not to be published!


## Test

1. test URLs are ok

```shell
(201605-release-fixME) $ htmlproof ./_site/
```

2. Visually test your changes or uploaded files...
