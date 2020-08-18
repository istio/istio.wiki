## Timeline

All dates are tentative

* (done) Warn on Slack/Discuss about the imminent branch cut: July 14th, 17th, 20th 2020.
* (done) Branch Cut: July 21, 2020 on SHA 2abe65ec2ed684a8524ad6e0d73c4242d222e31a
* 1st Async testing day kick off (1 week): July 29th, 2020
* 2nd Async testing day kick off: August 4th, 2020
* Code freeze: ~~August 12th, 2020~~ ~~August 13th, 2020~~ August 18th, 2020
* Release Date: ~~August 14th, 2020~~ ~~August 18th, 2020~~ August 20th, 2020


## Release Managers

* Cynthia Coan (Tetrate): [@SecurityInsanity](https://github.com/SecurityInsanity)
* Jimmy Chen (Google): [@JimmyCYJ](https://github.com/JimmyCYJ)
* Jonh Wendell (Red Hat): [@jwendell](https://github.com/jwendell)

The [Istio Slack](https://istio.slack.com/) channel `#release-17` can be used to reach out the release managers with questions about 1.7 release.

## Release Notes Draft
- Release Notes Draft: None yet
- Upgrade Notes Draft: None yet

For any new, user facing changes targeting Istio 1.7, please add a note below. Examples can be found from the previous release: https://istio.io/latest/news/releases/1.6.x/announcing-1.6/. Please format entries following the  [Release Note Schema](https://docs.google.com/document/d/1xiiCWfY8NwVd4mvvaIldzgnAHbmHWAfTFnPXZw53WbQ/edit).

## How do I get my changes into the release?

On **July 21, 2020**, the `release-1.7` branch will be created, based on `master`. Any changes on `master` before this date will be included in the release. Any changes after will have to be cherry picked.

To get a PR merged into the release branch, it must first be merged into the `master` branch. PRs can automatically be cherrypicked by adding the `cherrypick/release-1.7` label to the PR before it gets merged or by typing `/cherrypick release-1.7` in a comment after it is merged.

A PR on the release branch will only be approved if:
* The change is already on `master`.
  * exception: if a change only applies to the release branch, and should not go to `master`, a change can be submitted directly to the release branch, but please note this in the PR description.
* The change is a bug fix, documentation enhancement, or testing enhancement.
  * Changes that are risky may require a feature flag, especially after the 1.7.0 release.
  * Any change not meeting the above, such as a new feature or API, may require TOC approval.

Note: on the [istio.io](https://github.com/istio/istio.io) repo, changes should go directly to `master` until after the 1.7.0 launch. The changes will appear on [preliminary istio.io](https://preliminary.istio.io).

## Useful links to release managers
- [GitHub issue with steps to cook the release](https://github.com/istio/istio/issues/24473)
- [Release Management wiki](https://github.com/istio/istio/wiki/Istio-Release-Management)
- [1.7 original timeline document](https://docs.google.com/presentation/d/1zqDhHzs29jnHTF0CirZCnMhZh-rIdymKsCxBa1Qbx-Y/edit#slide=id.p)