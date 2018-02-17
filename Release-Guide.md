# Publish RC version

## [weseek/crowi-plus](https://github.com/weseek/crowi-plus)

1. Checkout the branch to release
1. Set the version to `package.json`
1. Commit and push
1. Release
    1. Go to https://github.com/weseek/crowi-plus/releases/new
    1. Input version
    1. Check to `This is a pre-release`

## [weseek/crowi-plus-docker](https://github.com/weseek/crowi-plus-docker)

1. Checkout `master` branch
1. Create a new branch named `rc/vX.X.X-RC`
1. Modify `Dockerfile`

    ```Dockerfile
    ENV APP_VERSION vX.X.X-RC
    ```

1. Commit and push
1. Release
    1. Go to https://github.com/weseek/crowi-plus-docker/releases/new
    1. Input version **and select the target branch correctly**
    1. Check to `This is a pre-release`

