## Generate Distribution Certificate
Distribution certificates are only valid for a year at a time and must be re-generated. Note: You must have access to the Apple Developer account and the certificates repo in order to generate new certs.

```
$ git clone git@github.com:ZachOrr/tba-ios-certificates.git
$ cd tba-ios-certificates
$ bundle install
$ bundle exec fastlane match
```

Machines or users looking to pull new distribution certs can do so via match from TBA for iOS.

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