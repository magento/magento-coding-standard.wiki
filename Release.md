### Steps to release the Magento Coding Standards

1. Increment the version in `composer.json`
1. Run `composer update magento/magento-coding-standard` to update the `composer.lock`
1. Open a PR and merge it to develop branch 
1. Merge develop to master branch
1. Create a [new release on Github](https://github.com/magento/magento-coding-standard/releases)
1. Ensure the new version is available in [packagist](https://packagist.org/packages/magento/magento-coding-standard)
1. :loudspeaker: Notify the [#coding-standard channel](https://app.slack.com/client/T4YUW69CM/CFC88F1C6) (from the Magento Open Source workspace)
1. Update `composer.json` from `magento-api-index`, `mray` and `uct` pointing to the new magento-coding-standard version
1. Open a PR (for each repo) and merge it to develop
1. Update `composer.lock` for `magento-commerce/magento2ce` and `magento-commerce/magento2ee`
1. Open a PR (for both repos) and run tests `@magento run all tests`
1. :ballot_box_with_check: Make sure that all tests are green 🟢 Specifically, we need Static tests to be green