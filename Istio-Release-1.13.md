## Timeline

* Branch Cut/Feature Freeze: January 20th, 2021 at

https://github.com/istio/istio/commit/42a66dc3d18315013319c8c2cee40cf3e34cea66

* Code Freeze: February 4th, 2021
* Release Date: February 8th, 2021

### Point releases

TODO

## Release Managers

* Steven Landow - Google ([stevenctl](https://github.com/stevenctl))
* Lei Tang - Google ([lei-tang](https://github.com/lei-tang))
* Elizabeth Avelar - SAP ([eliavem](https://github.com/eliavem))

## How do I get my changes into the release?

On Jan 20, 2021, the `release-1.13` branch will be created, based on `master`. Any changes on `master` before this date will be included in the release. Any changes after will have to be cherry picked.

To get a PR merged into the release branch, it must first be merged into the `master` branch. PRs can automatically be cherrypicked by typing by adding the `cherrypick/release-1.13` label to the PR.

A PR on the release branch will only be approved if:
* The change is already on `master`.
  * exception: if a change only applies to the release branch, and should not go to `master`, a change can be submitted directly to the release branch, but please note this in the PR description.
* The change is a bug fix, documentation enhancement, or testing enhancement.
  * Changes that are risky may require a feature flag, especially after the 1.13.0 release.
  * Any change not meeting the above, such as a new feature or API, may require TOC approval.

Note: on the [istio.io](https://github.com/istio/istio.io) repo, changes should go directly to `master` until after the 1.13.0 launch. The changes will appear on [preliminary istio.io](https://preliminary.istio.io).