## Create New Version
Before shipping a new build, make sure we're on a new version. If you're unsure if the current version of the app is a "new" version, you can check using fastlane

```
$ bundle exec fastlane ensure_version_bump
```

If you need to create a new version, this can also be done via fastlane. Decide what type of version the new version should be.

|version_type|version before|version after|
|---|---|---|
|major|v2.3.1|v**3.0.0**|
|minor|v2.3.1|v2.**4.0**|
|patch|v2.3.1|v2.3.**2**|
|build|v2.3.1b302|v2.3.1b**303**|

Once you've decided the type of version, we can create a new version via fastlane.

```
$ bundle exec fastlane new_version version_type:{version_type}
```

fastlane will automatically create a new commit for the version bump. When creating a new major, minor, or patch version, fastlane will also generate a corresponding release notes file (at `release_notes/{version_number}`. These are the notes that will be used when submitting to the App Store.

## Ship Beta Build
There's two ways to ship a new beta build - via CI or manually. Shipping a beta build via CI has the advantages that anyone can kickoff a new beta build (they don't necessarily need access to the certificates repo or production secrets), but someone with access to iTunes Connect must login and handle TestFlight details. Shipping a beta build manually requires the user to have access to the certificates repo, iTunes Connect, and productions secrets, as well as setting up code signing for the project, but will automatically manage setting up the beta build changelog in TestFlight, as well as distributing the beta build to testers.

### Via CI
Shipping a beta build is self-serve and can be done by anyone. Add the `[beta]` tag to the beginning of a commit and push to master, or create a pull request.

```
$ git commit -m "[beta] Beta v2.3.1"
$ git push master
```

A GitHub release will be created for the beta build with release notes, the built `.ipa` file, and compressed bundle of `.dSYM` files. After a beta build has been pushed to iTunes Connect and has finished processing, someone will have to login and setup the "What to Test" information, as well as distribute the build to beta testers. Steps on how to do this aren't documented here. Here's the [TestFlight documentation](https://developer.apple.com/testflight/), where that information probably also isn't. Godspeed.

Generating release notes for a beta build can be done via fastlane.

```
$ bundle exec fastlane commit_changelog_short
```

### Manually
Only users with access to iTunes Connect and the certificate repo can ship beta builds manually. Make sure you've installed all necessary dependencies and setup your `Secrets.plist`, as outlined in the [Setup Guide](https://github.com/the-blue-alliance/the-blue-alliance-ios/wiki/Setup). As a sanity check, running the tests and confirming everything passes before shipping a beta build is recommended.

```
$ bundle exec fastlane test
$ bundle exec fastlane beta
```

Running the `beta` lane locally will wait for iTunes Connect to finish processing the build, set the "What to Test" notes, and distribute the new build to beta testers automatically. A tag will be created at the beta commit, however, a GitHub release must be created manually. Be sure to upload the built `.ipa` and `.dSYM.zip` files.

## Ship App Store Build
(Soon tm)

## Configuring Code Signing via Xcode
Using the fastlane `beta` lane should manage configuring code signing for our project. However, in the case that something fails, we can configure code signing for our project in Xcode.

Before starting, pull the latest code signing certificates

```
$ bundle exec fastlane match
```

1. Open the workspace file (`the-blue-alliance-ios.xcworkspace`)
2. Click `the-blue-alliance-ios` project in the project navigator
3. On the left sidebar, under `Targets` click `The Blue Alliance`
3. Click the `General` tab along the top bar
4. Under the `Signing (Release)` section, select the provision profile downloaded by `match` (`match AppStore com.the-blue-alliance.tba`)
5. The `Team` and `Signing Certificate` should update according to the selected provisioning profile.

![](https://i.imgur.com/8JAcykh.png)