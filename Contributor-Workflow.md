> [Wiki](Home) ▸ **Contributor Workflow**

This is where the preparation of the next release happens. You typically add new content or update existing pages.

One important part is refreshing of *monthly* dataset for maps or dashboards, see [[Keep Frankenstein alive]] for details.


# Precondition
You have already a cloned the repo and it is up to date with latest master.

```shell
$ cd repos/website
(whatever) $ git checkout master
(master) $ git pull
```


# Steps

## Release Development Branch Setup

If not already done remotely , create a local release development branch (**convention**:
`<4-digit-year><2-digit-month>-release`, i.e. `201605-release`):

```shell
(master) $ git checkout -b 201606-release
(201606-release) $ 
```

or track and contribute on the already created release development branch

```shell
(master) $ git checkout 201606-release
(201606-release) $
```

(You can also easily switch to the relevant branch in RStudio)


# Steps

## Development

1. implement your feature, one step at a time, **one small digestible chunk at a time**.

1. [[test locally|Local Testing]], i.e. generate the site and see that your
   feature is ok (and the rest has not been broken!)

   ```shell
   (es-fix-it) $ JEKYLL_ENV=development bundle exec jekyll serve --future --config _config.yml,_config_dev.yml
   ```

The two config files are concatenated and the second one, `_config_dev.yml`,
overwrites the `url:` and `baseurl:` properties from the first one,
`_config.yml` so your site can be tested at <http://localhost:4000>.

1. commit the changes with a
   [meaningful message](http://stackoverflow.com/a/43631/963575).

   ```shell
   (201606-release) $ git add this_file_that_i_changed.md
   (201606-release) $ git commit -m "improved algorithm description of xyzzy"
   ```

   **Tip**: one chunk == one commit (once you have tested it).

   **Please** do not commit `Gemfile`,`Gemfile.lock`,`_site/`

1. eventually go on with other little chunks



## Collaboration

You now either think things are tidy and ok and/or would like to share what you
have done and see how to get to a pull request.

1. push your work done till now to the central repo:

   ```bash
   (201606-release) $ git push -u origin 201606-release
   ```

   Your feature branch `201606-release` is now centrally visible to all and not
   just sitting on your computer.

1. create a pull request either via
   [the browser](https://help.github.com/articles/creating-a-pull-request/) or
   [hub](https://hub.github.com/)

   ```bash
   (201606-release) $ hub pull-request -m 'described all data type and source: be the metadata help you!'
   ```

1. you could
   [ask for feedback/support](https://help.github.com/articles/using-pull-requests/#pull-request-discussion)
   or your teammates could
   [review your changes](https://help.github.com/articles/using-pull-requests/#reviewing-proposed-changes)

1. a teammate suggests some changes, you see his point and perform some more
   adjustments in your branch `201606-release`,  you `commit` and `push` them to
   the central repo (the `commit`s will stack up in the PR thread):

   ```bash
   (201606-release) $ git commit -m 'added range for INFLATION as suggested by @xyzzy'
   (201606-release) $ git push
   ```
