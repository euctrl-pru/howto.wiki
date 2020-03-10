> [Wiki](Home) ▸ **Workflow Initialization**


## Normal operations

* clone the repo

   ```bash
   $ cd <the directory/folder where I like to work>
   $ git clone https://github.com/euctrl-pru/website.git whatevernameilike
   ```

* set the repo up and running

   ```bash
   $ cd whatevernameilike
   ```



## Light cloning

This is useful when working on release branch changes.

Clone just latest versions of a branch: the idea is to run a pre-production
version in a web server locally, so no need of full repo history.

```bash
$ git clone --depth 10 --branch 201510-release https://github.com/euctrl-pru/website.git 201510-release
```

you can then commit and push to the relevant remote branch.
