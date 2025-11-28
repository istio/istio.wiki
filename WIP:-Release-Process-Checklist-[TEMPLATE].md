## Release Process Checklist

**Version**: [VERSION]

**Release Managers**: [NAMES AND GITHUB HANDLES]

This issue tracks all the steps needed to prepare and publish the [VERSION] release of Istio. Release managers should follow the checklist below to ensure a smooth release process. Take into account that during the release process, you will be redirected to specific documentation to better understand the specific steps or process of that step.

Please update the base template if you find any discrepancies or areas for improvement.

**Important**: All the created PR's created during the release process should follow this format in the Title `[Release-1.xx.x] Step description`, for example, if I'm going to add the cherry-pick label for the release, the PR should be named `[Release-1.28.0]Add cherrypick-release-1.28 label`. With these, it will be easier to get the related PR's for the release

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

### Step 0: Alpha Build (2 weeks before branch cut)

**Time Investment**: ~2 hours

**Prerequisites**: WG - Test and Release Maintainers' approval

- [ ] **Build and release [VERSION]-alpha.0** from master branch. Example: https://github.com/istio/release-builder/pull/2178
- [ ] **Get approval** from "WG - Test and Release Maintainers"
- [ ] **Monitor triggered [postsubmit](https://prow.istio.io/?repo=istio%2Frelease-builder&type=postsubmit) jobs** for completion
- [ ] **Trigger publish alpha release** after the postsubmit jobs are passing. Example: https://github.com/istio/release-builder/pull/2176
- [ ] **Test alpha build** with `--set hub=gcr.io/istio-prerelease-testing` flag

### Step 1: Update Dependencies (2 weeks out)
**Time Investment**: 30-60 minutes
**Command**: `REPO_ORG=istio STEP=1 ./release/branch.sh` for dry run verification and `DRY_RUN=false REPO_ORG=istio STEP=1 ./release/branch.sh` for actual execution of the step.
The STEP=1 runs the dependency update automation. PR example: https://github.com/istio/istio/pull/57949
- [ ] **Verify go-control-plane update** to main branch
- [ ] **Confirm make gen execution** completed successfully
- [ ] **Validate all tests pass** after dependency updates and PR is merged

### Step 2: Create Release Branches (1 week before)
**Time Investment**: Half-day with waiting periods
**Command**: `REPO_ORG=(myorg|istio) VERSION=[VERSION] STEP=2 ./release/branch.sh` for dry run verification and `DRY_RUN=false REPO_ORG=(myorg|istio) VERSION=[VERSION] STEP=2 ./release/branch.sh` for actual execution of the step.

- [ ] **The step create release-[VERSION] branches** across all Istio repositories:
  - [ ] istio/istio
  - [ ] istio/api
  - [ ] istio/ztunnel
  - [ ] istio/proxy
  - [ ] istio/client-go
  - [ ] istio/tools
  - [ ] istio/common-files
  - [ ] istio/release-builder
  - [ ] istio/enhancements
- [ ] **Set up branch protection** in test-infra for release-[VERSION]. Example [PR](https://github.com/istio/test-infra/pull/5755)
- [ ] **Verify all branches created** successfully

### Step 3: Set Up Prow on Release Branches
**Time Investment**: 2-4 hours (Including waiting times)
**Prerequisites**: T&R maintainer with Google Artifact Registry permissions (e.g. John Howard or Daniel Hawton)
**Command**: `REPO_ORG=myorg VERSION=[VERSION] STEP=3 ./release/branch.sh` for dry run verification and `DRY_RUN=false REPO_ORG=myorg VERSION=[VERSION] STEP=3 ./release/branch.sh` for actual execution of the step.
Running this command with DRY_RUN=false will open a PR like https://github.com/istio/test-infra/pull/5598, but because this automation is still incomplete, a few additional manual steps will be needed.

The output logs will tell you the necessary commands for retagging the image and should look something like the following:
```
2025/02/06 17:24:01 Please find a maintainer with sufficient permissions and have them run `gcloud container image add-tag gcr.io/istio-testing/build-tools:master-9a50b34135f1aa16b04d56dcb89c5b91101a28aa gcr.io/istio-testing/build-tools:release-1.27-9a50b34135f1aa16b04d56dcb89c5b91101a28aa`
2025/02/06 17:24:01 Please find a maintainer with sufficient permissions and have them run `gcloud container image add-tag gcr.io/istio-testing/build-tools-proxy:master-9a50b34135f1aa16b04d56dcb89c5b91101a28aa gcr.io/istio-testing/build-tools-proxy:release-1.27-9a50b34135f1aa16b04d56dcb89c5b91101a28aa`
```
You can query tags like this:
```
gcloud container images list-tags gcr.io/istio-testing/build-tools | grep master-latest
```

- [ ] **Run Prow setup automation**
- [ ] **Update testgrid/config.yaml** with [VERSION] entries. Example PR: https://github.com/istio/test-infra/blob/master/testgrid/config.yaml
- [ ] **Update prow/config/private-presets.yaml**. Example PR: https://github.com/istio/test-infra/blob/master/prow/config/private-presets.yaml
- [ ] **Cherry-pick the commit from the automation into this branch**, **close** the automation PR - CI checks depend on the manual changes you'll need to add to pass.
- [ ] **Remove duplicated BUILD_WITH_CONTAINER** environment entries
```
- name: BUILD_WITH_CONTAINER
  value: "0"
```
- [ ] **Update VERSION env var** from "master" to "[VERSION]" in release-builder config. Env var is located in: `prow/config/jobs/release-builder-1.28.yaml`
- [ ] **Run make gen** and merge PR after all the changes are done. Example PR: https://github.com/istio/test-infra/pull/5756

### Step 4: Repository Updates
**Time Investment**: 1-2 hours
**NOTE**: Do not start step 4 until the post submit jobs in step 3 are completed! Please check https://prow.istio.io/ to know the status of the post-submit jobs.
**Critical**: DO NOT MERGE the istio/common-files PR created by istio/istio post-submits a new PR will be created in the istio/common-files repo with a title like: Automator: update build-tools image@release-1.28 in istio/common-files@release-1.28. The work in this PR is only a portion of Step 5, and merging it will cause issues with reverting the repos to the main branch common-files. CLOSE THIS PR
**Command**: `REPO_ORG=istio VERSION=[VERSION] STEP=4 ./release/branch.sh` for dry run verification and `DRY_RUN=false REPO_ORG=istio VERSION=[VERSION] STEP=4 ./release/branch.sh` for actual execution of the step.

- [ ] **CThe automation will create PRs across repositories** for example:
     * https://github.com/istio/proxy/pull/6623
     * https://github.com/istio/release-builder/pull/2179
     * https://github.com/istio/enhancements/pull/197
     * https://github.com/istio/istio/pull/57979
     * https://github.com/istio/api/pull/3585
     * https://github.com/istio/ztunnel/pull/1656
     * https://github.com/istio/client-go/pull/2570
     * https://github.com/istio/tools/pull/3300
- [ ] **Verify all Step 4 postsubmit jobs** complete before proceeding with next step
Note: Wait for the new build images to be created at https://gcr.io/istio-testing/build-tools.
WARNING -- DO NOT MERGE Merge the PRs created by it, EXCEPT FOR ONE! As part of the istio/istio pull request post-submits, a new PR will be created in the istio/common-files repo with a title like: Automator: update build-tools image@release-1.28 in istio/common-files@release-1.28. The work in this PR is only a portion of Step 5, and merging it will cause issues with reverting the repos to the main branch common-files. CLOSE THIS PR. Example: (Closed https://github.com/istio/common-files/pull/1231)

### Step 5: Common Files Update
**Time Investment**: 30-60 minutes
**IMPORTANT** DO NOT START STEP 5 UNTIL ALL POSTSUBMIT JOBS FROM STEP 4 ARE COMPLETED. CHECK https://prow.istio.io/ FOR STATUS.
**Prerequisites**: All Step 4 postsubmit jobs completed
**Command**: `REPO_ORG=istio VERSION=[VERSION] STEP=5 ./release/branch.sh`

- [ ] **Update common-files** with release-[VERSION] build image. Example created by the automation: https://github.com/istio/common-files/pull/1232
- [ ] **Monitor postsubmit PRs** across repositories
- [ ] **Verify updates completed**

Note: Wait until step 5 PR merges and all the postsubmit generated PRs (to update common files in repos) merge. Note that one of the postsubmit jobs may fail, more precisely the one that updates the istio.io repository. As long as the failure is caused by the missing release branch (which should be created later by test maintainers), it can be ignored.

### Post automation manual steps

After the automation is complete, there are some manual steps that need to be completed to finish the branch cut.

- [ ] Ask admin to remove those branches with prefix `automatedBranch`. Write a message on [Slack](https://istio.slack.com/archives/C03NZ7QCL2H/p1760623911507419)
- [ ] Fix up test-infra proxy automated job to pull from the most recent stable Envoy release branch if (set `UPDATE_BRANCH`)
  - Check [version history](https://www.envoyproxy.io/docs/envoy/latest/version_history/version_history) or [release management](https://github.com/envoyproxy/envoy/blob/main/RELEASES.md) to find the latest stable minor version of Envoy.
  - https://github.com/istio/test-infra/pull/5758
- [ ] Verify that the github.com/envoyproxy/go-control-plane Go module dependencies match the latest commit before github.com/envoyproxy/envoy was branched.
  - Find the new Envoy branch in GitHub (https://github.com/envoyproxy/envoy/tree/release/v1.36 in this case) and click on `commits behind main` to find the commit where the branch happened (it should appear first in the chronologically-sorted commit list).
  - Click the sha to view the commit (which should look similar to https://github.com/envoyproxy/envoy/commit/ce94a616479be89f47b440a688fa6c8cbceb570d), then click the sha next to `1 parent` (or manually search the commit history on the main branch), which should take you to the last commit before the branch, which should look similar to https://github.com/envoyproxy/envoy/commit/63ee0dc79dce88117c6bd2df5a742f8eb67ea980).
  - Find this commit on the Envoy release branch commit history (https://github.com/envoyproxy/envoy/commits/release/v1.36 in this case), then search https://github.com/envoyproxy/go-control-plane/commits/main for either this commit or the most recent before it - not all commits will have a corresponding mirror commit). In this example, https://github.com/envoyproxy/go-control-plane/commit/58535202ab441f4a081410fb8eac61cc35562b32 is the go-control-plane commit we've chosen, which corresponds to https://github.com/envoyproxy/envoy/commit/6ab1e7afbfda48911e187c9d653a46b8bca98166.
  - Update the istio/istio and istio/proxy repos to use this commit for the github.com/envoyproxy/go-control-plane Go module dependency with `go get github.com/envoyproxy/go-control-plane@GITSHA` where GITSHA is the go-control-plane commit you've selected.
  - Example PR: https://github.com/istio/istio/pull/57999
  - Example PR: https://github.com/istio/proxy/pull/6631
- [ ] Update UPDATE_BRANCH in `bin/update_deps.sh` and `bin/update_ztunnel.sh` on release branch, then run those scripts and commit the changes.
  - https://github.com/istio/istio/pull/57997
- [ ] Bump [VERSION] to [VERSION+1] in the `master` branch
  - Example: Updates 1.28.0 to 1.29.0, 1.28-dev to 1.29-dev, etc
  - Example PR: https://github.com/istio/istio/pull/57996
- [ ] Post on [GitHub Discussions](https://github.com/istio/istio/discussions) announcing branch cut complete and PRs can be merged again.
- [ ] Ask istio.io team to run job to update to use the [VERSION] branch (probably Daniel Hawton). Verify the EOL date for the n-2 release as 6 weeks after the planned release date.
  - The `make` command documented at https://github.com/istio/istio.io/?tab=readme-ov-file#when-istio-source-code-is-branched can generate a PR similar to below. `make prepare-[VERSION]`
  - Example: https://github.com/istio/istio.io/pull/16936