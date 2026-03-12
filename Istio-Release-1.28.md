## Timeline
* Branch Cut / Feature Freeze: 15th of October, 2025
* Code Freeze / Release Candidate: 27th of October, 2025
* Release Date: scheduled 5th of November, 2025

Release Link: https://github.com/istio/istio/releases/tag/1.28.0

### Patch releases
- [1.28.1 Release](https://istio.io/latest/news/releases/1.28.x/announcing-1.28.1/)
- [1.28.2 Release](https://istio.io/latest/news/releases/1.28.x/announcing-1.28.2/)
- [1.28.3 Release](https://istio.io/latest/news/releases/1.28.x/announcing-1.28.3/)
- [1.28.4 Release](https://istio.io/latest/news/releases/1.28.x/announcing-1.28.4/)
- [1.28.5 Release](https://istio.io/latest/news/releases/1.28.x/announcing-1.28.5/)


## Release Managers

* Gustavo Meira - Microsoft ([grnmeira](https://github.com/grnmeira))
* Francisco Herrera - RedHat ([fjglira](https://github.com/fjglira))
* Darrin Cecil - Microsoft ([darrinthomascecil](https://github.com/darrinthomascecil))

## How do I get my changes into the release?

On the 15th of October, the primary RM will create the `release-1.28` branch, based on `master`. Any changes on `master` before this date will be included in the release. Any changes after will have to be cherry picked.

To get a PR merged into the release branch, it must first be merged into the `master` branch. PRs can automatically be cherrypicked by typing by adding the `cherrypick/release-1.28` label to the PR.

A PR on the release branch will only be approved if:

* The change is already on master.
  * exception: if a change only applies to the release branch, and should not go to master, a change can be submitted directly to the release branch, but please note this in the PR description.
* The change is a bug fix, documentation enhancement, or testing enhancement.
  * Changes that are risky may require a feature flag, especially after the 1.25.0 release.
  * Any change not meeting the above, such as a new feature or API, may require TOC approval.

Note that these policies may vary in different branch stages, for more details please check out [this document](https://github.com/istio/istio/blob/master/RELEASE_BRANCHES.md).

Release preparation Issue: https://github.com/istio/istio/issues/57810

Note: on the [istio.io](https://github.com/istio/istio.io) repo, changes should go directly to master until after the 1.28 launch. The changes will appear on [preliminary istio.io](https://preliminary.istio.io/).