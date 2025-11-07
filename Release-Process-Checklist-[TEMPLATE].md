## Release Process Checklist
**Version**: [VERSION]
**Release Managers**: [NAMES AND GITHUB HANDLES]

This issue tracks all the steps needed to prepare and publish the [VERSION] release of Istio. Release managers should follow the checklist below to ensure a smooth release process. Take into account that during the release process, you will be redirected to specific documentation to better understand the specific steps or process of that step.

Please update the base template if you find any discrepancies or areas for improvement.

---
## Progress Summary
Please update this with meaningful information to understand the current status of the Release Process
**Current Phase**: Pre-Release Setup
**Next Milestone**: Code Freeze on [DATE]

**Blockers**: If you find any blockers, please update this section to make everyone aware of the blocker

---

## Important Links

- **Release Wiki Page**: [Insert Link once it is created]
- **Release Slack Channel**: [Insert Link once it is created]

---

## Release automation Tool
The release-builder automation can be found in the master branch of https://github.com/istio/release-builder. Please before starting to work on the release, take a look at the specific information about the [Release Automation Tool](https://github.com/istio/istio/wiki/Release-Automation-To).

### Pre-Release Setup (2 weeks before branch cut)
**Time Investment**: 4-8 hours spread across release managers
**Duration**: 1-2 weeks

- [ ] **Create release wiki page** - [Template](https://github.com/istio/istio/wiki/Istio-Release-Management)
  - [ ] Add release manager names and GitHub handles
  - [ ] Set accurate dates for important events
- [ ] **Set up release manager team** with repository write access. Example: https://github.com/istio/community/pull/1674
- [ ] **Create dedicated Slack channel** for the release with a pinned thread for tracking. Example: https://istio.slack.com/archives/C09FETJR8UW
- [ ] **Add new cherrypick label** (cherrypick/release-[VERSION]). Example: https://github.com/istio/bots/pull/972
- [ ] **Create milestone** for next version ([NEXT_VERSION]). You can do it in the same PR as the previous step, for example: https://github.com/istio/bots/pull/972
- [ ] **Send GitHub Discussions announcements** about upcoming release. Example: https://github.com/istio/istio/discussions/57814
- [ ] **Fork required Istio repositories** for release managers
  - [ ] istio
  - [ ] api
  - [ ] client-go
  - [ ] common-files
  - [ ] enhancements
  - [ ] proxy
  - [ ] ztunnel
  - [ ] release-builder
  - [ ] test-infra
  - [ ] tools
If you don't have a fork already, you can do this from the console by running
```
gh repo fork --clone --default-branch-only https://github.com/istio/common-files --fork-name istio-common-files
```
- [ ] **Scrape GitHub issues** targeting the release, triage missing priorities