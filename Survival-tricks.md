# How to create a new git branch (e.g. when creating a new release branch)

The following contains the steps to create a new release branch for the airport dashboard but the idea is the same for creating any other branch.

## Switch to the branch you want to use as a basis for the new branch

We use the master branch in this example.

```shell
$ git checkout master
```

## Execute a pull to ensure you have the latest version

```shell

$ git pull
```

## Create new branch

We name the new branch '202204-release' in this example.

```shell
$ git checkout -b 202204-release
```

## Push the new branch and set the remote as upstream

```shell
$ git push --set-upstream origin 202204-release
```

# How to refresh the timestamp of Rmd files

```
find . -type f -name "*.Rmd" -exec touch {} \; -print
```


# How to remove Rmd.lock files with the html production fails files

```
find . -name "*.Rmd.lock~" -type f -print -delete
```

