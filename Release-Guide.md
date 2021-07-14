# Release GROWI

## GA version

1. [Merge master into release/current](https://github.com/weseek/growi/compare/release/current...weseek:master)

## RC version

1. Checkout the branch to release (rc/*)
1. Set the version to `package.json`
1. Commit and push

## Old minor version

1. Checkout the branch to development (dev/4.2.x)
1. Checkout the branch to release (e.g. `release/4.2.y`)
1. Commit and push


## Prepare for major/minor version update

- Update `bin/github-actions/update-readme.sh`
- Update `docker/README.md`

### Major version only

- Update `.github/workflows/release*.yml`
    - `CACHE_REF=weseek/growi-cache:X`

# Release slackbot-proxy package

## GA version

1. [Merge master into release/slackbot-proxy/current](https://github.com/weseek/growi/compare/release/slackbot-proxy/current...weseek:master)