# Steps to release the **Magento Coding Standard**

In order to avoid broken builds in the Magento ecosystem and major issues, we would like to check the `magento-coding-standard` against `magento2ce` and `magento2ee` prior to the release.

## Check `magento-coding-standard` in advance
The following instructions work for both `magento2ce` and `magento2ee`.

First of all, you'll need to get the latest changes from develop branch `git pull origin 2.4-develop`
(`git@github.com:magento-commerce/magento2*e.git`).

Then, you'll need to update the `composer.json` file as follows:
```
{
    ...
    "require-dev": {
        ...
        "magento/magento-coding-standard": "dev-[branch]"
        ...
    }
    ...
    "minimum-stability": "dev",
    "repositories": [
        {
            "type": "git",
            "url": "https://github.com/[fork]/magento-coding-standard"
        }
    ]

}
```
**Notes**:
- `fork`: your own fork or `magento` if you have already merged your changes
- `branch`: in case changes are not merged it will be your development branch, otherwise `develop`

Now, you need to follow these steps:
- Open a PR (for both repos) and run tests using `@magento run all tests` (write it as a comment on the `magento2ce` PR)
- If static tests fail 🔴 , then you need to perform changes in your code and you should not merge changes to `master` branch
- If tests all tests are green 🟢 (specifically, we need Static tests to be green) you can proceed with the release 

## Create a `magento-coding-standard` release
1. Open a PR for `magento-coding-standard` repo and merge your branch to `develop` if you haven't done this already
1. Create a new branch from `develop` (i.e., `release-vN`)
1. Increment the version in `composer.json`
1. Run `composer update` to update the `composer.lock`
1. Open a PR on `magento-commerce/magento-coding-standard` and merge it to `develop` branch
1. Merge `develop` branch to `master` branch creating a new PR on `magento-commerce/magento-coding-standard`
1. Create a [new release on Github](https://github.com/magento/magento-coding-standard/releases)
1. Ensure the new version is available in [packagist](https://packagist.org/packages/magento/magento-coding-standard)
1. :loudspeaker: Notify the [#coding-standard channel](https://app.slack.com/client/T4YUW69CM/CFC88F1C6) (from the Magento Open Source workspace)
1. Update `composer.lock` for `magento-commerce/magento2ce` and `magento-commerce/magento2ee` running `composer update magento/magento-coding-standard`
1. Open a PR (for both repos) and run tests `@magento run all tests`
1. :ballot_box_with_check: Make sure that all tests are green 🟢 (they should be green since you did not perform further changes)
1. You'll need to update `composer.json` for other repos such as `magento-api-index`, `mray` and `uct`. We need `magento-coding-standard` pointing to the newest release.
1. Update `composer.lock` for each repo you required by running `composer update magento/magento-coding-standard`
1. Open a PR for each repo you have updated and merge changes to develop