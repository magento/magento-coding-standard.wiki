## Steps to release the Magento Coding Standards

1. Increment the version in `composer.json`
1. Run `composer update magento/magento-coding-standard` to update the `composer.lock`
1. Open a PR and merge it to develop branch 
1. Merge develop to `master` branch
1. Create a [new release on Github](https://github.com/magento/magento-coding-standard/releases)
1. Ensure the new version is available in [packagist](https://packagist.org/packages/magento/magento-coding-standard)
1. :loudspeaker: Notify the [#coding-standard channel](https://app.slack.com/client/T4YUW69CM/CFC88F1C6) (from the Magento Open Source workspace)
1. Update `composer.json` from `magento-api-index`, `mray` and `uct` pointing to the new magento-coding-standard version
1. Open a PR (for each repo) and merge it to develop
1. Update `composer.lock` for `magento-commerce/magento2ce` and `magento-commerce/magento2ee`
1. Open a PR (for both repos) and run tests `@magento run all tests`
1. :ballot_box_with_check: Make sure that all tests are green 🟢  Specifically, we need Static tests to be green

### Check `magento-coding-standard` against magento2ce and magento2ee prior to release
The following instructions work for both `magento2ce` and `magento2ee`
1. Get the latest changes from develop branch `git pull origin 2.4-develop` (`git@github.com:magento-commerce/magento2*e.git`)
1. Assuming that you have already merged your changes to develop, **update `composer.json` file as follows**:
```
{
    "repositories": [
        {
            "type": "git",
            "url": "https://github.com/magento/magento-coding-standard"
        }
    ],
    "require": {
        "magento/magento-coding-standard": "dev-develop"
    }
}
```
1. Open a PR (for both repos) and run tests using `@magento run all tests`
1. If static tests fail 🔴 , then you need to perform changes in your code and you should not merge changes to `master` branch
1. If tests all tests are green 🟢 (specifically, we need Static tests to be green) you can proceed:

-  Merge develop to `master` branch
- Create a [new release on Github](https://github.com/magento/magento-coding-standard/releases)
- Ensure the new version is available in [packagist](https://packagist.org/packages/magento/magento-coding-standard)
- :loudspeaker: Notify the [#coding-standard channel](https://app.slack.com/client/T4YUW69CM/CFC88F1C6) (from the Magento Open Source workspace)
- Update `composer.json` from `magento-api-index`, `mray` and `uct` pointing to the new magento-coding-standard version
- Open a PR (for each repo) and merge it to develop
- Update `composer.lock` for `magento-commerce/magento2ce` and `magento-commerce/magento2ee`
- Open a PR (for both repos) and run tests `@magento run all tests`
- :ballot_box_with_check: Make sure that all tests are green 🟢  Specifically, we need Static tests to be green