# Istio Release 1.32

## Timeline

- **Branch Cut / Feature Freeze:** October 5, 2026
- **Code Freeze / Release Candidate:** October 26, 2026
- **Release Date:** November 5, 2026 (scheduled)

## Patch Releases

N/A

## Release Managers

- Jackson Greer - Microsoft ([jgreeer](https://github.com/jgreeer)) (Primary)
- Jianpeng He - Tetrate.io ([zirain](https://github.com/zirain))
- Jack Kawell - Solo.io ([jgkawell](https://github.com/jgkawell))

## How do I get my changes into the release?

On October 5, the primary release manager creates the `release-1.32` branch from `master`. Changes merged to `master` before this date are included; later changes require cherry-picking.

To merge a PR into the release branch:

1. The PR must first merge into `master`
2. Add the `cherrypick/release-1.32` label for automatic cherry-picking
3. Approval requires:
   - The change already exists on master (exception: release-branch-only changes noted in PR description)
   - The change is a bug fix, documentation enhancement, or testing enhancement
   - Risky changes may need feature flags post-1.32.0 release
   - New features or APIs may require TOC approval

See [RELEASE_BRANCHES.md](https://github.com/istio/istio/blob/master/RELEASE_BRANCHES.md) for detailed policies.

**Release Preparation Issue:** #61724

**Note:** On the [istio.io](https://github.com/istio/istio.io) repo, changes should go directly to master until after 1.32 launch, appearing on [preliminary.istio.io](https://preliminary.istio.io/).