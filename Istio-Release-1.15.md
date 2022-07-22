## Timeline

* Expected Branch Cut/Feature Freeze: July xxth, 2022 at commit TODO
* Expected Code Freeze: August xxth, 2022
* Expected Release Date: August xxth, 2022

### Point releases

TODO

## Release Managers
* xxx - yyy ([GregHanson](https://github.com/GregHanson))
* xxx - yyy ([lei-tang](https://github.com/lei-tang))

## How do I get my changes into the release?
On July xxth, 2022, the `release-1.15` branch will be created, based on `master`. Any changes on `master` before this date will be included in the release. Any changes after will have to be cherry picked.

To get a PR merged into the release branch, it must first be merged into the `master` branch. PRs can automatically be cherrypicked by typing by adding the `cherrypick/release-1.15` label to the PR.

A PR on the release branch will only be approved if:

* The change is already on master.
  * exception: if a change only applies to the release branch, and should not go to master, a change can be submitted directly to the release branch, but please note this in the PR description.
* The change is a bug fix, documentation enhancement, or testing enhancement.
  * Changes that are risky may require a feature flag, especially after the 1.14.0 release.
  * Any change not meeting the above, such as a new feature or API, may require TOC approval.

Note: on the [istio.io](https://github.com/istio/istio.io) repo, changes should go directly to master until after the 1.15.0 launch. The changes will appear on [preliminary istio.io](https://preliminary.istio.io/).