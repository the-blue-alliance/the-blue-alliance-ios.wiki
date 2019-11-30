## Generate Distribution Certificate
Distribution certificates are only valid for a year at a time and must be re-generated. You must delete the old, expired certificate before generating a new certificate. Note: You must have access to the Apple Developer account and the certificates repo in order to generate new certs.

```
$ git clone git@github.com:ZachOrr/tba-ios-certificates.git
$ cd tba-ios-certificates
$ bundle install
$ bundle exec fastlane match nuke distribution
$ bundle exec fastlane match
```

Machines or users looking to pull new distribution certs can do so via match from TBA for iOS. This is only necessary if you're going to ship an update to the App Store from your local machine, which isn't advised. CI handles this for us automatically.

```
$ cd the-blue-alliance-ios
$ bundle exec fastlane match
```

## Generate Push Certificate
Push certificates are only valid for just over a year at a time and must be re-generated. Note: You must have access to the Apple Developer account in order to generate new certs.

```
$ bundle exec fastlane pem --p12_password {some_new_password}
```

New push certs will not be generated if the existing push certs are still valid for the next 30+ days. You can override this functionality by passing pem a `--force` flag.

After generating a new push cert, upload the generated `.p12` file to Firebase.

![](https://i.imgur.com/Am6MAZk.png)

## Update React Native Code
See the [Update React Native Code section of the React Native page](https://github.com/the-blue-alliance/the-blue-alliance-ios/wiki/React-Native#updating-react-native-code)

## Updating a Dependency
As a note - GitHub's vulnerability alerts are usually a little misleading for this repo. We pull in a handful of node dependencies for React Native via npm, which generally get used on the web. These sort of vulnerable dependencies can be dangerous when running on the web, but are very rarely dangerous when running in a compiled iOS app.

Be careful to only update the necessary dependency - updating all of the dependencies for the project could have unintended consequences.

### Cocoapods Dependency

```
$ bundle exec pod update {dependency_name}
```

### node/npm Dependency for React Native
Make sure you run these commands in the `subtrees/the-blue-alliance-react` directory

```
$ npm update --save {dependency_name}
```

Or, to just fix vulnerable dependencies

```
$ npm audit
$ npm audit fix
```

Afterwards, make sure to push these changes to the `the-blue-alliance-react` repo, as described in the [Pushing Code Changes section of the React Native page](https://github.com/the-blue-alliance/the-blue-alliance-ios/wiki/React-Native#pushing-code-changes)

## Symbolicate Crash Logs

Firebase's upload dSYM feature seems to be buggy, so this will walk through how to upload dSYM files manually.

### Find dSYM Bundle

Where to find dSYM files depends on how the build was shipped. If the build was shipped via ci, the dSYM files should be attached to a [GitHub Release](https://github.com/the-blue-alliance/the-blue-alliance-ios/releases). If the build was shipped manually on your local machine, you can find the dSYM files [via your Archives in Xcode](https://docs.fabric.io/apple/crashlytics/missing-dsyms.html#xcarchives). Finally, if you don't know where the build came from, you can find some of the dSYM symbols [via App Store Connect](https://docs.fabric.io/apple/crashlytics/missing-dsyms.html#downloading-bitcode-dsyms).

### Upload dSYM Bundle

The details of this will be better kept up-to-date [by Firebase](https://firebase.google.com/docs/crashlytics/get-deobfuscated-reports), but for now, here's what you run in the project's root

```
$ Pods/Fabric/upload-symbols -gsp the-blue-alliance-ios/GoogleService-Info.plist -p ios {path_to_dsym.zip}
```