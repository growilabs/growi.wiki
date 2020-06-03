# Release GA version

1. [Merge master into release/current](https://github.com/weseek/growi/compare/release/current...weseek:master)

# Release RC version

## [weseek/growi](https://github.com/weseek/growi)

1. Checkout the branch to release (rc/*)
1. Set the version to `package.json`
1. Commit and push

# Prepare for Major/Minor version update

- Update `bin/github-actions/update-readme.sh`
- Update `docker/README.md`

## Major version only

- Update `.github/workflows/release*.yml`
    - `CACHE_REF=weseek/growi-cache:X`