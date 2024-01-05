## Timeline

* Branch Cut / Feature Freeze: October 16th, 2023
* Code Freeze / Release Candidate: November 1st, 2023
* Expected Release Date: November 14th, 2023

### Point releases

## Release Managers

* Xiaopeng Han - Daocloud ([hanxiaop](https://github.com/hanxiaop))
* Aryan Gupta - Google ([aryan16](https://github.com/aryan16))
* Jianpeng He - Tetrate ([zirain](https://github.com/zirain))

## How do I get my changes into the release?
On October 16th, 2023, the primary RM will create the `release-1.20` branch, based on `master`. Any changes on `master` before this date will be included in the release. Any changes after will have to be cherry picked.

To get a PR merged into the release branch, it must first be merged into the `master` branch. PRs can automatically be cherrypicked by typing by adding the `cherrypick/release-1.20` label to the PR.

A PR on the release branch will only be approved if:

* The change is already on master.
  * exception: if a change only applies to the release branch, and should not go to master, a change can be submitted directly to the release branch, but please note this in the PR description.
* The change is a bug fix, documentation enhancement, or testing enhancement.
  * Changes that are risky may require a feature flag, especially after the 1.20.0 release.
  * Any change not meeting the above, such as a new feature or API, may require TOC approval.

Note: on the [istio.io](https://github.com/istio/istio.io) repo, changes should go directly to master until after the 1.20.0 launch. The changes will appear on [preliminary istio.io](https://preliminary.istio.io/).