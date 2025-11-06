# The Release Automation Tool

This document provides information for using the release automation tool as an Istio Release Manager.

## Location

The release-builder automation is located in the master branch of https://github.com/istio/release-builder. As a Release Manager, you must fork this repository into your own organization since the automation requires submitting PRs to trigger GitHub workflows rather than running locally.

## Prerequisites

Before using the release-builder tool, complete these setup steps:

### Repository Setup
Fork the following repositories into your own organization for dry-run testing:
- [release-builder](https://github.com/istio/release-builder) (primary automation tool)
- istio
- api
- client-go
- common-files
- enhancements
- proxy
- ztunnel
- test-infra
- tools

**Note**: The complete list of required repositories is specified in [release/branch.sh](https://github.com/istio/release-builder/blob/master/release/branch.sh).

### Documentation Review
Check the release-builder [README](https://github.com/istio/release-builder/blob/master/README.md) to understand the tool's architecture. While complete comprehension isn't required, familiarity with the concepts will help during execution.

## Configuration Files

The `release` folder contains three critical configuration files:

### trigger-branch
Controls version and automation step execution:
VERSION=1.28
STEP=1

**Alternative**: Skip file modification by setting environment variables directly:
```bash
REPO_ORG=istio STEP=x ./release/branch.sh
```

### trigger-build
Specifies the tag for building new versions:

### trigger-publish
Defines the tag for release publication:

**Important**: Both trigger-build and trigger-publish files must be pushed to the release branch to trigger the postsubmit jobs that build and publish releases.

## Authentication Setup

### GitHub CLI Authentication

Each time you start the build container, authenticate with GitHub: `gh auth login`
Watch for errors; you may need to run with sudo if authentication fails.

### GitHub Token Configuration

For non-dry runs, ensure the `GITHUB_TOKEN` environment variable is set within the build container. The automation requires this token with repo permissions to interact with GitHub APIs.

Recommended startup sequence:
```
gh auth login
GITHUB_TOKEN=$(gh auth token) make shell
```

This ensures the builder container has the required environment variable for all automation steps.

## Running the Automation Tool

### Basic Execution
```
gh auth login
GITHUB_TOKEN=$(gh auth token) make shell
REPO_ORG=istio STEP=x ./release/branch.sh
```

### Cross-Organization PR Creation

After merging https://github.com/istio/release-builder/pull/2134, you can create PRs from forked repositories:
```
gh auth login
GITHUB_TOKEN=$(gh auth token) make shell
DRY_RUN=false PR_REPO_ORG=istio REPO_ORG=zirain VERSION=1.27 STEP=5 ./release/branch.sh
```

Parameter definitions:
- PR_REPO_ORG: Target organization where the PR will be created
- REPO_ORG: Source organization from where the PR will be created

**Critical**: Always run with DRY_RUN=true first to verify expected output and validate step execution.

Efficiency tip: You only need to run gh auth login and make shell once per session. After executing make shell, you operate within the builder container and can run multiple automation steps.

## Platform-Specific Configuration

### macOS Requirements

* Docker Desktop Configuration

Recent Docker Desktop versions may require the DOCKER_HOST environment variable:
`DOCKER_HOST="unix:///var/run/docker.sock" make shell`

* Credential Helper Setup

Install the Docker credential helper to prevent authentication errors:
`brew install docker-credential-helper`

* Docker Configuration

Edit `~/.docker/config.json` and change credsStore to credstore:
```
{
"credstore": "osxkeychain"
}
```

## Troubleshooting Common Issues

* CLA (Contributor License Agreement) Failures

Symptom: Automation fails due to missing email in commits, often caused by GitHub privacy settings.

Solution:
```
gh pr checkout [PR_NUMBER]
git commit --amend --reset-author
git push --force
```

* Authentication Errors

Workaround for persistent authentication issues:
1. Navigate to the clone folder within the builder container
2. Check changes with `git status`
3. Manually push changes to your fork
4. Verify GitHub token has appropriate repository permissions

## Debug Steps

1. Verify all environment variables are set correctly
2. Confirm GitHub token has repo permissions
3. Check Docker connectivity (especially on macOS)
4. Validate repository fork permissions
5. Ensure trigger files are properly configured

## Best Practices

1. Always dry-run first: Use `DRY_RUN=true` to validate automation steps
2. Verify prerequisites: Confirm all repositories are forked and accessible
3. Monitor output: Watch for authentication and permission errors
4. Test incrementally: Run steps individually to isolate issues
5. Document issues: Keep notes on encountered problems for future releases

## Security Considerations

- GitHub tokens require repo permissions for automation
- Never commit tokens to repository files
- Use environment variables for sensitive information
- Verify forked repositories maintain appropriate access controls