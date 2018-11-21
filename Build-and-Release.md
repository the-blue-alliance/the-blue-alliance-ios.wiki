## Create New Version
|version_type|version before|version after|
|---|---|---|
|major|v2.3.1|v**3.0.0**|
|minor|v2.3.1|v2.**4.0**|
|patch|v2.3.1|v2.3.**2**|
|build|v2.3.1b302|v2.3.1b**303**|

`$ bundle exec fastlane new_version version_type:{version_type}`

fastlane will automatically create a new commit for the version bump. When creating a new major, minor, or patch version, fastlane will also generate a corresponding release notes file (at `release_notes/{version_number}`. These are the notes that will be used when submitting to the App Store.

## Ship Beta Build
### Via CI
Shipping a beta build is self-serve and can be done by anyone. Add the `[beta]` tag to the beginning of a commit and push to master, or create a pull request.

```
$ git commit -m "[beta] Beta v2.3.1"
$ git push master
```

### Manually
Only users with access to iTunes Connect and the certificate repo can ship beta builds manually. Make sure you've installed all necessary dependencies and setup your `Secrets.plist`, as outlined in the [Setup Guide](https://github.com/the-blue-alliance/the-blue-alliance-ios/wiki/Setup).
```
$ bundle exec fastlane match
$ bundle exec fastlane beta
```

This also assumes you have the code signing setup in Xcode properly. Set that up between the `match` and `beta` commands.

## Ship App Store Build
(Soon tm)