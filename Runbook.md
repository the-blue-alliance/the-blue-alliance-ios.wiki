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

All dSYM files are automatically downloaded from App Store Connect and uploaded to Firebase daily [via CI](https://github.com/the-blue-alliance/the-blue-alliance-ios/blob/c7b4f59880901564f265484028c9a2639f0256a7/.travis.yml#L36). However, if something goes wrong, symbol files can be uploaded to Firebase manually.

### Find dSYM Bundle

Download the dSYM symbols [via App Store Connect](https://docs.fabric.io/apple/crashlytics/missing-dsyms.html#downloading-bitcode-dsyms) by going to `Apps` -> `The Blue Alliance` -> `Activity` -> `Select the version/build number` -> `Click Download dSYM`.

### Upload dSYM Bundle

You can upload dSYM files by going to the Firebase project, clicking the `Crashlytics` tab in the sidebar, selecting `The Blue Alliance for iOS` project, clicking the `dSYMs` tab, and uploading dSYM zip files.

![](https://zachorr.com/tba/firebase-dsym.png)

The web interface can be buggy sometimes and fail. Uploading via the command line is a more reliable way of uploading dSYM files. The details of this will be better kept up-to-date [by Firebase](https://firebase.google.com/docs/crashlytics/get-deobfuscated-reports), but for now, here's what you run in the project's root

```
$ Pods/Fabric/upload-symbols -gsp the-blue-alliance-ios/GoogleService-Info.plist -p ios {path_to_dsym.zip}
```