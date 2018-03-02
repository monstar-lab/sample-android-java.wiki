## Prerequisites

Creating [DeployGate](https://deploygate.com/) account.

Please get "API key" from [profile page](https://deploygate.com/settings).

## Setting

### 1. setup build config

Please refer to https://github.com/DeployGate/gradle-deploygate-plugin#gradle-way

You need to config `build.gradle` and `app/build.gradle`.

### 2. setup CircleCI config

Please change `./gradlew :app:assembleRelease` to `./gradlew :app:uploadDeployGateRelease` in `.circleci/config.yml`.

### 3. setup CircleCI environment variable

Please set environment variable to repository setting page. `https://circleci.com/gh/[owner]/[repository name]/edit#env-vars`

- **DEPLOYGATE_USER_NAME**: user name of DeployGate account.
- **DEPLOYGATE_API_TOKEN**: API key from profile page.
