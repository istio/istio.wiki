## Timeline

* Expected Branch Cut/Feature Freeze: August 1st, 2022 at commit TODO
* Expected Code Freeze: August 17th, 2022
* Expected Release Date: August 24th, 2022

### Point releases

## Release Managers

* Sam Naser - Google ([Monkeyanator](https://github.com/Monkeyanator))
* Aryan Gupta - Google ([aryan16](https://github.com/aryan16))
* Ziyang Xiao ([ZiyangXiao](https://github.com/ZiyangXiao))
* Daniel Hawton - solo.io ([dhawton](https://github.com/dhawton))

## How do I get my changes into the release?
On August 1st, 2022, the `release-1.15` branch will be created, based on `master`. Any changes on `master` before this date will be included in the release. Any changes after will have to be cherry picked.

To get a PR merged into the release branch, it must first be merged into the `master` branch. PRs can automatically be cherrypicked by typing by adding the `cherrypick/release-1.15` label to the PR.

A PR on the release branch will only be approved if:

* The change is already on master.
  * exception: if a change only applies to the release branch, and should not go to master, a change can be submitted directly to the release branch, but please note this in the PR description.
* The change is a bug fix, documentation enhancement, or testing enhancement.
  * Changes that are risky may require a feature flag, especially after the 1.15.0 release.
  * Any change not meeting the above, such as a new feature or API, may require TOC approval.

Note: on the [istio.io](https://github.com/istio/istio.io) repo, changes should go directly to master until after the 1.15.0 launch. The changes will appear on [preliminary istio.io](https://preliminary.istio.io/).