# The Release automation Tool
Here you are going to find all the useful information for the release automation tool.

## Location
The release-builder automation can be found in the master branch of https://github.com/istio/release-builder. If you are working on a release as Release Manager, you will need to fork this repo into your own org, as you will need to submit PRs into the repo to trigger the automation to run on GitHub rather than locally.

## Prerequistes
These are the prerequisites to start using the release-builder tool
* Fork the release-builder [repository](https://github.com/istio/release-builder).
* Fork all of the other Istio repos specified in [release/branch.sh](https://github.com/istio/release-builder/blob/master/release/branch.sh) into your own organization, so that you can dry-run against it. This repositories are:
  * istio
  * api
  * client-go
  * common-files
  * enhancements
  * proxy
  * ztunnel
  * release-builder
  * test-infra
  * tools

## Important information
Spend time understanding the release-builder [README](https://github.com/istio/release-builder/blob/master/README.md) tool. Don't worry if you don't understand all of it; it's not really necessary to work through the rest of these steps, but having some understanding will help. Here are the important things you must know:

### Configuration files in the tool
The `release` folder contains three configuration files
* trigger-branch: this contains the version and step for the automation to work on. For example:
```
VERSION=1.28
STEP=1
```
Note: you can skip this step by setting the env vars: `REPO_ORG=istio STEP=x` every time that you run a release automation script. Take into account that release automation steps do not need toed the PR creation in the release-builder repository.
* trigger-build: this contains the tag for the release-builder to use to build a new version. For example:
```
1.28.0
```
* trigger-publish: this contains the tag that the release-builder will publish for the release. For example
```
1.28.0
```
Before you start testing the automation with dry runs, update those files to whatever you need them to be. 
Note: Both trigger-**** configuration files need to be pushed to the release branch to trigger the postsubmit jobs that are going to build a publish the release.

### Running shell with the tool
Each time you start the build container tool with make shell, you will need to:

* Run gh auth login (watch for errors; you may need to run this command with sudo)
* You also need to remember that for non-dry runs, you need to ensure that the GITHUB_TOKEN environment variable is set within the build container. Note that the automation does not care at all if you've logged in with the gh CLI. The token that you use has to have repo permissions. If you don't do this, the automation will fail when trying to interact with GitHub by pushing, creating PRs, etc.

To ensure that the GitHub token is set every time in the builder container, start the shell like this:
```
gh auth login
GITHUB_TOKEN=$(gh auth token) make shell
```
This will ensure that the builder container that you are going to use to run the automation step has the needed env var

## How to run the tool
You can easily run the tool by:
```
gh auth login
GITHUB_TOKEN=$(gh auth token) make shell
REPO_ORG=istio STEP=x ./release/branch.sh
```
After the merge of this [PR](https://github.com/istio/release-builder/pull/2134), we can create a PR from forked repositories by using:
**Important** Remember to run first with `DRY_RUN=true` all the commands to check the output and verify that the expected step is being executed correctly

```
gh auth login
GITHUB_TOKEN=$(gh auth token) make shell
DRY_RUN=false PR_REPO_ORG=istio REPO_ORG=zirain VERSION=1.27 STEP=5 ./release/branch.sh
```
Where:
* PR_REPO_ORG: is the target organization where the PR is going to be created
* REPO_ORG: is the source organization from where the PR is going to be created

Note: you just need to run the gh login and the make shell once. After running the make shell, you are going to be inside the builder container, so you can run all the automation steps from inside the container

## macOS specifics
* Later versions of Docker Desktop for Mac may require the [DOCKER_HOST](https://docs.docker.com/desktop/setup/install/mac-permission-requirements/#installing-symlinks) environment variable set so the build container can communicate with Docker on the host.
```
DOCKER_HOST="unix:///var/run/docker.sock" make shell
```
* Run `brew install docker-credential-helper` first to avoid difficult-to-spot errors in the scripts.
* Edit `~/.docker/config.json`, change the line `credsStore` (two s) to credstore

## Common issues with the automator tool
If you hit CLA issues from the automation, omitting your email address in the commit (possibly due to [configuring GitHub to keep your email address private](https://docs.github.com/en/account-and-profile/setting-up-and-managing-your-personal-account-on-github/managing-email-preferences/setting-your-commit-email-address)), you may need to check out the PR branch locally and manually update the author, then force push the commit back to the branch.

```
gh pr checkout [PR_NUMBER]
git commit --amend --reset-author
git push --force
```

Also, you may find other authentication errors. You may workaround those failures by navigating into the clone folder in the builder container and checking the changes with `git status` and pushing those changes manually to your fork

