## Timeline

* Branch Cut / Feature Freeze: Expected January 21st, 2025
* Code Freeze / Release Candidate: Expected ~~February 4th, 2025~~ February 18th, 2025
* Expected Release Date: Expected ~~February 11th, 2025~~ February 25th, 2025

Note: KubeCon EU 2025 is April 1st-4th.

### Point releases

## Release Managers

* Mike Morris - Microsoft ([mikemorris](https://github.com/mikemorris))
* Daniel Hawton - Solo.io ([dhawton](https://github.com/dhawton))
* Faseela K - Ericsson ([kfaseela](https://github.com/kfaseela))

## How do I get my changes into the release?
On January 21st, the primary RM will create the `release-1.25` branch, based on `master`. Any changes on `master` before this date will be included in the release. Any changes after will have to be cherry picked.

To get a PR merged into the release branch, it must first be merged into the `master` branch. PRs can automatically be cherrypicked by typing by adding the `cherrypick/release-1.25` label to the PR.

A PR on the release branch will only be approved if:

* The change is already on master.
  * exception: if a change only applies to the release branch, and should not go to master, a change can be submitted directly to the release branch, but please note this in the PR description.
* The change is a bug fix, documentation enhancement, or testing enhancement.
  * Changes that are risky may require a feature flag, especially after the 1.25.0 release.
  * Any change not meeting the above, such as a new feature or API, may require TOC approval.

Note: on the [istio.io](https://github.com/istio/istio.io) repo, changes should go directly to master until after the 1.25 launch. The changes will appear on [preliminary istio.io](https://preliminary.istio.io/).