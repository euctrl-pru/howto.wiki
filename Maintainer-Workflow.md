> [Wiki](Home) ▸ **Contributor Workflow**


# Precondition
You have already a cloned the repo and it is up to date with latest master.

```shell
$ cd repos/website
(whatever) $ git checkout master
(master) $ git pull
```


# Steps

## Bugfix Branch Setup

Create a bugfix branch (**convention**:
`<4-digit-year><2-digit-month>-release-fix<something>`, i.e.
`201605-release-fixME`):

```shell
(master) $ git checkout -b 201605-release-fixME
(201605-release-fixME) $ 
```

or track and contribute on the already created bugfix branch

```shell
(master) $ git checkout 201605-release-fixME
(201605-release-fixME) $
```


## Development
1. implement your fixes, one step at a time, one small digestible chunk at a time.
1. [[test locally|Local Testing]], i.e. generate the site and see that your
   feature is ok (and the rest has not been broken!)

   ```shell
   (201605-release-fixME) $ JEKYLL_ENV=development bundle exec jekyll serve --future --config _config.yml,_config_dev.yml
   ```

The two config files are concatenated and the second one, `_config_dev.yml`,
overwrites the `url:` and `baseurl:` properties from the first one,
`_config.yml` so your site can be browsed at <http://localhost:4000>.

1. commit the changes with a [meaningful message](http://stackoverflow.com/a/43631/963575).

   ```shell
   (201605-release-fixME) $ git add this_file_that_i_changed.md
   (201605-release-fixME) $ git commit -m "improved algorithm description of xyzzy"
   ```

   **Tip**: one chunk == one commit (once you have tested it).

   **Please** do not commit `Gemfile`,`Gemfile.lock`,`_site/`



## Collaboration

You now either think things are tidy and ok and/or would like to share what you
have done and see how to get to a pull request.

1. push your work done till now to the central repo:

   ```bash
   (201605-release-fixME) $ git push -u origin 
   ```

   Your bugfix branch `201605-release` is now centrally visible to all and not
   just sitting on your computer.

1. create a pull request either via
   [the browser](https://help.github.com/articles/creating-a-pull-request/) or
   [hub](https://hub.github.com/)

   ```bash
   (201605-release-fixME) $ hub pull-request -m 'described all data type and source: be the metadata help you!'
   ```

1. you could
   [ask for feedback/support](https://help.github.com/articles/using-pull-requests/#pull-request-discussion)
   or your teammates could
   [review your changes](https://help.github.com/articles/using-pull-requests/#reviewing-proposed-changes)

1. a teammate suggests some changes
1. you see his point and perform some more adjustments in your branch
   `201605-release-fixME` and `commit` and `push` them to the central repo (the
   `commit`s will stack up in the PR thread):

   ```bash
   (201605-release-fixME) $ git commit -m 'added range for INFLATION as suggested by @xyzzy'
   (201605-release-fixME) $ git push
   ```
