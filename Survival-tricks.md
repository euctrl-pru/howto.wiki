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