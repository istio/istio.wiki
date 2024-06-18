## Timeline

* Branch Cut / Feature Freeze: Expected July 15th, 2024
* Code Freeze / Release Candidate: Expected August 5th, 2024
* Expected Release Date: Expected August 12th, 2024

### Point releases

## Release Managers

* Sumit Vij - Credit Karma ([thedebugger](https://github.com/thedebugger))
* Zhonghu Xu - Huawei ([hzxuzhonghu](https://github.com/hzxuzhonghu))
* Mike Morris - Microsoft ([mikemorris ](https://github.com/mikemorris ))


## How do I get my changes into the release?
On July 15th, 2024, the primary RM will create the `release-1.23` branch, based on `master`. Any changes on `master` before this date will be included in the release. Any changes after will have to be cherry picked.

To get a PR merged into the release branch, it must first be merged into the `master` branch. PRs can automatically be cherrypicked by typing by adding the `cherrypick/release-23` label to the PR.

A PR on the release branch will only be approved if:

* The change is already on master.
  * exception: if a change only applies to the release branch, and should not go to master, a change can be submitted directly to the release branch, but please note this in the PR description.
* The change is a bug fix, documentation enhancement, or testing enhancement.
  * Changes that are risky may require a feature flag, especially after the 23 release.
  * Any change not meeting the above, such as a new feature or API, may require TOC approval.

Note: on the [istio.io](https://github.com/istio/istio.io) repo, changes should go directly to master until after the 23 launch. The changes will appear on [preliminary istio.io](https://preliminary.istio.io/).