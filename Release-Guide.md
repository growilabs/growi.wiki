# Release @growi/app package

## Release GA version

1. Find "Release vX.Y.Z" from [Pull requests](https://github.com/weseek/growi/pulls)
1. Merge

## Release RC version

1. Set the version to release to all of `package.json` on `master` branch
    - Create PR to bump versions(#bump-majorminor-version) if you need
    - Use `bump-versions:*` scripts according to [#bump-majorminor-version](#bump-majorminor-version) section
1. Checkout the branch to release (rc/*)
1. Commit and push

## Release old minor version

1. Create PR from dev/x.x.x into release/x.x.x
1. Merge


## Bump major/minor version

- Run script
    - major:
        ```
        yarn bump-versions:premajor
        yarn bump-versions:slackbot-proxy
        ```
    - minor:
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