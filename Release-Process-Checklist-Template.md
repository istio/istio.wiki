Note: to use the release template to your release, go to [issues](https://github.com/istio/istio/issues), select new blank issue and copy and paste the entire content of this template into the issue (Select edit to copy the md text)

## Release Process Checklist

**Version**: [VERSION]

**Release Managers**: [NAMES AND GITHUB HANDLES]

This issue tracks all the steps needed to prepare and publish the [VERSION] release of Istio. Release managers should follow the checklist below to ensure a smooth release process. Take into account that during the release process, you will be redirected to specific documentation to better understand the specific steps or process of that step.

Please update the base template if you find any discrepancies or areas for improvement.

**⚠️Important**: 

All the created PR's created during the release process should follow this format in the Title `[Release-1.xx.x] Step description`, for example, if I'm going to add the cherry-pick label for the release, the PR should be named `[Release-1.28.0]Add cherrypick-release-1.28 label`. With these, it will be easier to get the related PR's for the release

---
## 🔄 Progress Summary

Please update this with meaningful information to understand the current status of the Release Process

  - [ ] Pre-Release (2 weeks before branch cut)
      - [ ] Setup (2 weeks before branch cut)
      - [ ] Step 1: Update Dependencies (2 weeks before branch cut)
      - [ ] Alpha Build
      - [ ] Step 2: Create Release Branches (1 week before branch cut)
      - [ ] Step 3: Set Up Prow on Release Branches
      - [ ] Step 4: Repository Updates
      - [ ] Step 5: Common Files Update
      - [ ] Post automation manual steps
  - [ ] Release Preparation Phase
      - [ ] Code Freeze Implementation
      - [ ] Beta Testing Preparation
      - [ ] Release Candidate Phase
  - [ ] Final Release of the Istio version
      - [ ] Release Notes Generation
      - [ ] Final Release

**Blockers**: If you find any blockers, please update this section to make everyone aware of the blocker

---

## Important Links

- **Release Wiki Page**: [Insert Link once it is created]
- **Release Slack Channel**: [Insert Link once it is created]

---

## Release Schedule

Offsets are from branch cut (T). Adjust for holidays, conferences, and RM availability.

| Date | Milestone | Notes |
|------|-----------|-------|
| T-28 | Release issue created, Slack channel | Setup phase begins |
| T-24 | RM team PR, cherrypick label + milestone PR | Community + bots PRs |
| T-14 | Update dependencies (Step 1) | Run automation early; the PR merge lagged the automation run by 3 days in 1.29 |
| T    | Alpha build + Feature Freeze + Branch cut | Create release-[VERSION] branches |
| T+21 | Beta build | Test with prerelease images |
| T+28 | Code Freeze | Cherry-picks need RM approval |
| T+29 | RC0 build | Contact Sergii; long-running tests need 3+ days |
| T+31 | RC1 (if needed) | 1.29 needed rc.0 through rc.3 over 13 days — budget for churn |
| T+32 | Release notes finalized, istio.io PR | Coordinate with docs team |
| T+38 | [VERSION] Final Release | Coordinate with Craig Box for Netlify |
| GA+12d | n-2 EOL announcement | 30 days before n-2 EOL. Owned by the **n-2 RMs** — listed here because this release's GA date sets it |
| GA+6wk | n-2 EOL | Owned by the **n-2 RMs**. Per support policy |

Record slips inline rather than overwriting, e.g. `May 18 (delayed from May 14 target)`.
Add ⚠️ rows for RM unavailability so cover is visible at a glance.

---

## Release automation Tool

The release-builder automation can be found in the master branch of [istio/release-builder](https://github.com/istio/release-builder) repository. Please before starting to work on the release, take a look at the specific information about the [Release Automation Tool](https://github.com/istio/istio/wiki/Release-Automation-To). Take into account that all the automation step are being run from this repository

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

If you don't have a fork already, you can do this from the console by running:
```
gh repo fork --clone --default-branch-only https://github.com/istio/<REPO_NAME> --fork-name istio-<REPO_NAME>
```
For example:
```
gh repo fork --clone --default-branch-only https://github.com/istio/common-files --fork-name istio-common-files
gh repo fork --clone --default-branch-only https://github.com/istio/api --fork-name istio-api
```
- [ ] **Scrape GitHub issues** targeting the release, triage missing priorities

### Step 1: Update Dependencies (2 weeks before branch cut)

**Time Investment**: 30-60 minutes

**Command**: `REPO_ORG=istio STEP=1 ./release/branch.sh` for dry run verification and `DRY_RUN=false REPO_ORG=istio STEP=1 ./release/branch.sh` for actual execution of the step. Remember that the script source is the [release-builder](https://github.com/istio/release-builder) repository.

The STEP=1 runs the dependency update automation. PR example: https://github.com/istio/istio/pull/57949

- [ ] **Verify go-control-plane update** to main branch
- [ ] **Confirm make gen execution** completed successfully
- [ ] **Validate all tests pass** after dependency updates and PR is merged

### Alpha Build (manual — no automation step)

**Time Investment**: ~2 hours

**Prerequisites**: WG - Test and Release Maintainers' approval

- [ ] **Build and release [VERSION]-alpha.0** from master branch. Example: https://github.com/istio/release-builder/pull/2178
- [ ] **Get approval** from "WG - Test and Release Maintainers"
- [ ] **Monitor triggered [postsubmit](https://prow.istio.io/?repo=istio%2Frelease-builder&type=postsubmit) jobs** for completion
- [ ] **Trigger publish alpha release** after the postsubmit jobs are passing. Example: https://github.com/istio/release-builder/pull/2176
- [ ] **Test alpha build** with `--set hub=ghcr.io/istio/prerelease-testing` flag.
- [ ] **Flip the GitHub release from draft to published** at https://github.com/istio/istio/releases - the publish step creates a draft release, it needs to be manually marked as pre-release and published

### Step 2: Create Release Branches (1 week before the branch cut date)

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

⚠️ **In addition to the SHA-based retagging above**, you also need to create the `-latest` tags for the release branch. Without these, CI jobs on the release branch will fail because they use the `-latest` tag as a build cache. These are NOT produced by the automation and must be done manually:
```
gcloud container images add-tag gcr.io/istio-testing/build-tools:master-latest gcr.io/istio-testing/build-tools:release-[VERSION]-latest
gcloud container images add-tag gcr.io/istio-testing/build-tools:master-latest-arm64 gcr.io/istio-testing/build-tools:release-[VERSION]-latest-arm64
gcloud container images add-tag gcr.io/istio-testing/build-tools-proxy:master-latest gcr.io/istio-testing/build-tools-proxy:release-[VERSION]-latest
gcloud container images add-tag gcr.io/istio-testing/build-tools-proxy:master-latest-arm64 gcr.io/istio-testing/build-tools-proxy:release-[VERSION]-latest-arm64
```

- [ ] **Run Prow setup automation**
- [ ] **Add private deps configmaps** for the release in [`prow/cluster/private/release-deps.yaml`](https://github.com/istio/test-infra/blob/master/prow/cluster/private/release-deps.yaml) - copy the previous version's two configmaps (`-istio-deps` and `-release-deps`) and update branch references [PR example](https://github.com/istio/test-infra/pull/5843)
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
- [ ] **Verify and update the min K8s version supported for the release**. The Step 3 automation clones the previous release's K8s test matrix into `prow/config/jobs/istio-[VERSION].yaml`. Realign it to the new release's actual supported range now (rather than waiting for RC). RMs determine the range with TOC input. Max is typically the latest K8s release, min is 3 past versions (so for a 1.36 max, min is 1.33). Note the historical pattern shifts +1 per release in `supportStatus.yml`. The supported range often lags upstream K8s EOL (Istio commonly ships supporting K8s versions already EOL'd by upstream). Three places need updating:
  - [ ] **Get TOC sign-off** on the K8s range. Post in the release Slack channel cc TOC members. Decide whether to track upstream K8s EOL strictly or follow the +1 historical pattern.
  - [ ] **istio/istio.io**: add new release entry to [`data/compatibility/supportStatus.yml`](https://github.com/istio/istio.io/blob/master/data/compatibility/supportStatus.yml) above the previous release. Set `k8sVersions` (claimed support) and `testedK8sVersions` (curated test list).
  - [ ] **istio/istio**: bump `MinK8SVersion` in [`istioctl/pkg/install/k8sversion/version.go`](https://github.com/istio/istio/blob/master/istioctl/pkg/install/k8sversion/version.go). Add new version constants and test cases in `version_test.go` (move `isValid: true` to the new floor, mark older as invalid with logMsg). Land on master, cherry-pick to release branch. Example PRs: #45275, #58485.
  - [ ] **istio/test-infra**: prune `integ-k8s-XXX` jobs from [`prow/config/jobs/istio-[VERSION].yaml`](https://github.com/istio/test-infra/tree/master/prow/config/jobs) for K8s versions below the new floor. Each k8s job is ~200 lines. Run `make gen` to regenerate `prow/cluster/jobs/.../*.gen.yaml` and commit both source and generated files. Optional follow-up: add jobs for new K8s versions in the upper supported range if missing.

### Step 4: Repository Updates

**Time Investment**: 1-2 hours

**NOTE**: Do not start step 4 until the post submit jobs in step 3 are completed! Please check https://prow.istio.io/ to know the status of the post-submit jobs.

**Critical**: DO NOT MERGE the istio/common-files PR created by istio/istio post-submits a new PR will be created in the istio/common-files repo with a title like: Automator: update build-tools image@release-1.28 in istio/common-files@release-1.28. The work in this PR is only a portion of Step 5, and merging it will cause issues with reverting the repos to the main branch common-files. **CLOSE THIS PR**

**Command**: `REPO_ORG=istio VERSION=[VERSION] STEP=4 ./release/branch.sh` for dry run verification and `DRY_RUN=false REPO_ORG=istio VERSION=[VERSION] STEP=4 ./release/branch.sh` for actual execution of the step.

- [ ] **The automation will create PRs across repositories** for example:
     * https://github.com/istio/proxy/pull/6623
     * https://github.com/istio/release-builder/pull/2179
     * https://github.com/istio/enhancements/pull/197
     * https://github.com/istio/istio/pull/57979
     * https://github.com/istio/api/pull/3585
     * https://github.com/istio/ztunnel/pull/1656
     * https://github.com/istio/client-go/pull/2570
     * https://github.com/istio/tools/pull/3300
- [ ] **Verify all Step 4 postsubmit jobs** complete before proceeding with next step

**Note**: Wait for the new build images to be created at https://gcr.io/istio-testing/build-tools.
WARNING -- DO NOT MERGE Merge the PRs created by it, EXCEPT FOR ONE! As part of the istio/istio pull request post-submits, a new PR will be created in the istio/common-files repo with a title like: Automator: update build-tools image@release-1.28 in istio/common-files@release-1.28. The work in this PR is only a portion of Step 5, and merging it will cause issues with reverting the repos to the main branch common-files. CLOSE THIS PR. Example: (Closed https://github.com/istio/common-files/pull/1231)

### Step 5: Common Files Update

**Time Investment**: 30-60 minutes

**⚠️IMPORTANT⚠️** DO NOT START STEP 5 UNTIL ALL POSTSUBMIT JOBS FROM STEP 4 ARE COMPLETED. CHECK https://prow.istio.io/ FOR STATUS.

**Prerequisites**: All Step 4 postsubmit jobs completed

**Command**: `REPO_ORG=istio VERSION=[VERSION] STEP=5 ./release/branch.sh`

- [ ] **Update common-files** with release-[VERSION] build image. Example created by the automation: https://github.com/istio/common-files/pull/1232
- [ ] **Monitor postsubmit PRs** across repositories
- [ ] **Verify updates completed**

**Note**: Wait until step 5 PR merges and all the postsubmit generated PRs (to update common files in repos) merge. Note that one of the postsubmit jobs may fail, more precisely the one that updates the istio.io repository. As long as the failure is caused by the missing release branch (which should be created later by test maintainers), it can be ignored.

### Post-automation manual steps

After the automation is complete, there are some manual steps that need to be completed to finish the branch cut.

- [ ] Ask admin to remove those branches with prefix `automatedBranch`. Write a message on [Slack](https://istio.slack.com/archives/C03NZ7QCL2H/p1760623911507419)
- [ ] Fix up test-infra proxy automated job to pull from the most recent stable Envoy release branch if (set `UPDATE_BRANCH`)
  - Check [version history](https://www.envoyproxy.io/docs/envoy/latest/version_history/version_history) or [release management](https://github.com/envoyproxy/envoy/blob/main/RELEASES.md) to find the latest stable minor version of Envoy.
  - https://github.com/istio/test-infra/pull/5758
  - **⚠️ Only set `UPDATE_BRANCH` to an envoy release branch if istio master is already tracking that same envoy release branch (e.g. envoy main points to future v1.N+1 AND envoy release/v1.N+1 already exists).** If envoy release/v1.N+1 does NOT exist yet, keep `UPDATE_BRANCH=main` until it is cut. Switching to an older envoy release branch (e.g. release/v1.N) while proxy code expects newer envoy APIs will cause build failures due to bazel dep renames and API changes. Example: [istio/test-infra#5886](https://github.com/istio/test-infra/pull/5886) reverted this change for 1.30 because envoy v1.38 wasn't released yet.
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
- [ ] **Add release-[VERSION] to dependabot.yml** in repos that track per-release dependency updates
  - [ ] istio/istio - add `target-branch: "release-[VERSION]"` stanza mirroring the previous release block in `.github/dependabot.yml`
  - [ ] istio/ztunnel - same
  - Optional cleanup: drop the N-3 release stanzas (now EOL) in the same or follow-up PR
  - Note: istio/proxy uses dependabot for security-only on master; per-release dependabot is not the convention there
- [ ] Post on [GitHub Discussions](https://github.com/istio/istio/discussions) announcing branch cut complete and PRs can be merged again.
- [ ] Ask istio.io team to run job to update to use the [VERSION] branch (probably Daniel Hawton).
  - The `make` command documented at https://github.com/istio/istio.io/?tab=readme-ov-file#when-istio-source-code-is-branched can generate a PR similar to below. `make prepare-[VERSION]`
  - Example: https://github.com/istio/istio.io/pull/16936
- [ ] **Update EOL dates** in istio/istio.io [`data/compatibility/supportStatus.yml`](https://github.com/istio/istio.io/blob/master/data/compatibility/supportStatus.yml)
  - [ ] Set the **n-2** release's EOL to 6 weeks after this release's GA date.
  - [ ] Re-check **every entry carrying an `~Expected` eolDate**. Setting a new GA date shifts the projected EOL of every still-supported release, and those projections are often left stale. Correct them in the same PR.
  - [ ] Notify the **n-2 release managers** of the confirmed EOL date. The 30-day EOL announcement and the flush release are theirs to run (RM tenure runs ~9 months, through EOL), but they cannot schedule either until this release's GA date is fixed.

### Release Preparation Phase

This are step that goes before to release the new version, this steps includes releasing beta and rc versions, testing, announces, etc. 

**⚠️ Important**: Please take into account also that each time you publish a **beta/rc/official** release build, make sure that the build/helm charts/images are published correctly to **all** of:
* GitHub releases https://github.com/istio/istio/releases
* Container images `docker.io/istio` — images are pushed **only** to Docker Hub
* OCI Helm charts `ghcr.io/istio/release/charts`
* Helm charts, rpms and debs https://blob.istio.io/istio-release

These targets come from `DOCKER_HUB`, `HELM_HUB_RELEASE` and `R2_HELM_URL` in release-builder `release/publish.sh`. Publishing to `gcr.io/istio-release` was retired as part of the infra migration ([istio/istio#59558](https://github.com/istio/istio/issues/59558)) — do not verify against it.

#### Code Freeze Implementation

- [ ] **Announce code freeze** to community on [slack](https://istio.slack.com/archives/CFXS256EQ/p1761663829607889), discussion
- [ ] **Review feature status** with workgroup leads and TOC

#### Beta Testing Preparation and test

**Command:** `./bin/istioctl install --set profile=demo -y --set hub=ghcr.io/istio/prerelease-testing`

- [ ] Run `make shell` then `./bin/update_deps.sh` on the release branch in istio/istio. PR and merge the resulting diff.
- [ ] Trigger a beta or release candidate build. Example: https://github.com/istio/release-builder/pull/2188
- [ ] **Verify download functionality**. Verify that you are able to [download](https://gcsweb.istio.io/gcs/istio-prerelease/prerelease/) the beta build, untar the file and install using the command from above and run bookinfo to validate the version.
- [ ] **Publish** the beta or release candidate. Example [PR
](https://github.com/istio/release-builder/pull/2189)
- [ ] Post on [GitHub Discussions](https://github.com/istio/istio/discussions) and slack announcing availability of beta or release candidate. 
Note: Release managers may not have permission to post in the Announcements category on GitHub Discussions, get a TOC or Steering member to change the category after posting.

#### Release candidate phase

**When:** 10-14 days before the release date

- [ ] Confirm the min K8s version was updated in Step 3 (TOC sign-off, `supportStatus.yml`, `MinK8SVersion`, prow `integ-k8s` jobs). If skipped, do it now.
- [ ] Run the same steps from previous step to build, verify and publish the release candidate version. Examples PR for [build](https://github.com/istio/release-builder/pull/2192) and [publish](https://github.com/istio/release-builder/pull/2193)
- [ ] Confirm all build artifacts are published correctly to every target listed under **Release Preparation Phase** above (GitHub releases, `docker.io/istio`, `ghcr.io/istio/release/charts`, `blob.istio.io/istio-release`).
- [ ] Contact Sergii Shapar on Istio Slack and ask him to run the long-running tests on the build, and any subsequent release candidate builds if there winds up being more than one. Take into account that long run test need at least 3 days to get results so you need to contact him to start testing in order to do a complete verification of the RC.


### Final Release of the Istio version

This are the final steps to release the new version, please take into accoun that this are the most critical steps, in case of any doubt don't doubt into reach a previos RM or @Daniel Hawton to solve the doubt

#### Release Notes Generation

The information about the use of the release note tools is located here: https://github.com/istio/tools/tree/master/cmd/gen-release-notes.

**Time Investment**: One week + reviews. Preparing the release notes for a major release is time consuming. ** Publishing requires approval from [istio/wg-docs-maintainers-infra](https://github.com/orgs/istio/teams/wg-docs-maintainers-infra), not release managers, a maintainer with admin privileges to handle the GitHub branch switch, and someone with Netlify and Google Custom Search Engine privileges (currently Craig Box) to cut over the release branch.
Before starting, ensure you have up-to-date forks of the **istio**, **API**, and **tools** repositories, all checked out within the **same parent folder**.

**Crucially:** These forks must contain the correct branch history. You need both the `release-N` (the current version you're working on) and `release-N-1` (the previous version) branches. Simply forking the `master` branch is not enough.

**Command:**
```bash
./gen-release-notes --notes ../../../istio --oldBranch 1.27.0 --newBranch release-1.28
```

- [ ] **Use release notes tooling** to generate from PR annotations
- [ ] **Review with docs team** and work group leads
- [ ] **Follow release notes schema**
- [ ] **Prepare upgrade notes**

Example [PR](https://github.com/istio/istio.io/pull/16961)

**Note**:
The output of the tool will fail linting. Once you've copied the content into the right place in your fork of the isio.io repo, run make lint than go get a cup of coffee. Five to ten minutes later, you'll have a list of things that are wrong with the automatically generated content that you'll need to work through. The biggest source of errors is that there can't be more then one blank line between any line in the file, headers must be surrounded by blank lines, all istio.io links must be relative and that there will be trailing whitespace that will need removing. To fix the last of these, run s`ed -i 's/[[:space:]]*$//' file.txt;` this will clean up the trailing whitespace that will otherwise drive you slightly mad trying to find (since its not always quite on the line indicated by the tool)

#### Release the version

- [ ] Update istio.io docs to the new version following the steps at https://github.com/istio/istio.io?tab=readme-ov-file#creating-a-majorminor-release
- [ ] Ask @kfaseela or @craigbox to stay up on the release day, need one of them to operate Netlify.
- [ ] Run the build, publish and run the verifications steps using the same concept from beta and release candidates version. Examples PR for [build](https://github.com/istio/release-builder/pull/2196) and [publish](https://github.com/istio/release-builder/pull/2197)
- [ ] Confirm all build artifacts are published correctly to every target listed under **Release Preparation Phase** above (GitHub releases, `docker.io/istio`, `ghcr.io/istio/release/charts`, `blob.istio.io/istio-release`).

- [ ] **Send release announcements**. Publish on discussion and slack the release Istio version announce. Addtionally, currently Craig Box handles all the twitter announcements related to Istio and he usually sends release related announcements on twitter. Coordinate with him. Examples: [discuss](https://discuss.istio.io/t/istio-1-17-is-out/14951), [twitter](https://twitter.com/IstioMesh/status/1625654199336968197?cxt=HHwWioDR8bL4vY8tAAAA)
- [ ] Update the description in the release slack channel to reflect the official release date.

## Documentation References

- [Release Manager Expectations](https://github.com/istio/istio/wiki/release-manager-expectations)
- [Istio Release Management](https://github.com/istio/istio/wiki/Istio-Release-Management)
- [Release Notes Schema](https://github.com/istio/istio/tree/master/releasenotes)

