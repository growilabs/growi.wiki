# Release @growi/app package

## Release GA version

1. Make `release/current` unprotected from [Branch protection rules](https://github.com/weseek/growi/settings/branches)
1. Find "Release vX.Y.Z" from [Pull requests](https://github.com/weseek/growi/pulls)
1. Merge
1. Make `release/current` protected

## Release RC version

1. Checkout the branch to release (rc/*)
1. Set the version to `package.json`
1. Commit and push

## Release old minor version

1. Checkout the branch to development (dev/4.2.x)
1. Checkout the branch to release (e.g. `release/4.2.y`)
1. Commit and push


## Bump major/minor version

- Run script
    - major:
        ```
        yarn bump-versions:premajor
        yarn bump-versions:slackbot-proxy
        ```
    - major:
        ```
        yarn bump-versions:preminor
        yarn bump-versions:slackbot-proxy
        ```
- Update `packages/app/bin/github-actions/update-readme.sh`
- Update `packages/app/docker/README.md`

### The processes needed when bumping major version

- Update `.github/workflows/release*.yml`
    - `CACHE_REF=weseek/growi-cache:X`

# Release @growi/slackbot-proxy package

## GA version

1. [Merge master into release/slackbot-proxy/current](https://github.com/weseek/growi/compare/release/slackbot-proxy/current...master)