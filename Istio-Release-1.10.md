## Timeline

📣 Release has been pushed back 1 week from May 11th to May 18th 📣

* Branch Cut/Feature Freeze: April 6th, 2021
* Community Async Test Week #1: April 13th, 2021
* Community Async Test Week #2: April 20th, 2021
* Code Freeze: May 11th, 2021
* Release Date: May 18th, 2021


## Release Managers

* Sam Naser (Google): [@Monkeyanator](https://github.com/Monkeyanator)
* Zhihan Zhang (Tetrate): [@ZhiHanZ](https://github.com/ZhiHanZ)

## Release Notes Draft

* Release Notes Draft: https://docs.google.com/document/d/1YtcXFMo_hmcHyOUxvtANyX2TdeYM1NdWzKmjKmT95cM/edit?usp=sharing
* Upgrade Notes Draft: https://docs.google.com/document/d/15m04m_phaAUYnhEVTnMLZuJTSjU1QVh8bCwUR4UEPp8/edit?usp=sharing

For any new, user facing changes targeting Istio 1.10, please add a note below. Examples can be found from the previous release: https://istio.io/news/2019/announcing-1.3/#release-notes. Please format entries following the  [Release Note Schema](https://docs.google.com/document/d/1xiiCWfY8NwVd4mvvaIldzgnAHbmHWAfTFnPXZw53WbQ/edit).

## How do I get my changes into the release?

On TODO, the `release-1.10` branch will be created, based on `master`. Any changes on `master` before this date will be included in the release. Any changes after will have to be cherry picked.

To get a PR merged into the release branch, it must first be merged into the `master` branch. PRs can automatically be cherrypicked by typing by adding the `cherrypick/release-1.10` label to the PR.

A PR on the release branch will only be approved if:
* The change is already on `master`.
  * exception: if a change only applies to the release branch, and should not go to `master`, a change can be submitted directly to the release branch, but please note this in the PR description.
* The change is a bug fix, documentation enhancement, or testing enhancement.
  * Changes that are risky may require a feature flag, especially after the 1.10.0 release.
  * Any change not meeting the above, such as a new feature or API, may require TOC approval.

Note: on the [istio.io](https://github.com/istio/istio.io) repo, changes should go directly to `master` until after the 1.10.0 launch. The changes will appear on [preliminary istio.io](https://preliminary.istio.io).
