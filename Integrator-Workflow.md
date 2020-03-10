> [Wiki](Home) ▸ **Integrator Workflow**

Your team has decided to integrate a pull request (PR) in
`master`, you are given the task to merge it.

# Preconditions

1. You have already cloned the repo, see [[Workflow Initialization|Workflow Initialization]].

2. Your `master` branch is up-to-date
   ```bash
   (master) $ git pull
   ```

2. The release branch (i.e. `201605-release`) or fix (i.e.
   `201605-release-fixME`) has successfully been build by
   [TravisCI](https://travis-ci.org/euctrl-pru/website/builds) and has no merge
   conflicts

3. you configuration is such that tags will be pushed with commits (this is
   needed only once per machine):

   ```shell
   $ git config --global push.followTags true
   ```



# Steps

1. switch to the relevant branch, i.e. the bugfix one:

   ```shell
   (master) $ git checkout 201605-release-fixIT
   ```
1. make sure everything compiles and works ok

1. switch to `master` and merge (`--squash` is for compressing all commits in the branch into a single bundle) the relevant branch:

   ```shell
   (master) $ git checkout master
   (master) $ git merge --squash 201605-release-fixIT
   (master) $ git commit -m "May 2016 Release"
   ```

1. check which is the latest tag used for the relevant release, i.e. for 2016
   (v2) May (5) release it could be `v2.5.4`

   ```shell
   (master) $ git tag -l
   v2.2.0
   v2.2.1
   v2.3.0
   v2.3.1
   v2.3.2
   v2.4.0
   v2.4.1
   v2.4.2
   v2.5.0
   v2.5.1
   v2.5.2
   v2.5.3
   v2.5.4
   ```

1. **tag** the latest release/fix commit so that Travis CI will automatically
   trigger a deployment when you will merge:

   ```shell
   (master) $ git tag -af v2.6.0 -m "June 2016 Release"
   (master) $ git push origin --follow-tags master
   ```

1. Check [TraviCI](https://travis-ci.org/euctrl-pru/website) and make sure the
   automatic build succeeded

1. Check [euctrl-pru.github.io commits](https://github.com/euctrl-pru/euctrl-pru.github.io/commits/master)
   in order to see that a new one has been added by TravisCI.

1. Wait some minutes to check [ansperformance.eu](http://ansperformance.eu) for the relevant changes.

