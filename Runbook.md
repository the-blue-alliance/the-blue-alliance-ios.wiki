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

## Generate Push Certificates
(coming soon)