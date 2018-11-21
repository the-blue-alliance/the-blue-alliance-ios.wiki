The Blue Alliance for iOS uses React Native to power one-off year-specific views populated by JSON blobs. The Match Breakdown view is an example of a view that is specific to a year, populated via unstructured data from the API, and must be updated every year. Building these views in React Native allows us to easily work with unstructured data, be maintained by non-mobile developer, and ship new or updated views **without needing users to update their app**.

![](https://github.com/the-blue-alliance/the-blue-alliance-react/blob/master/screenshots/header.png)

## Production Bundle Lifecycle
A React Native bundle is built and compiled with the app binary when building using the Release build configuration via the `Bundle React Native code and images` build phase. This is so users downloading the app from the App Store or TestFlight can view the React Native views without needing to download anything. The [React Native service](https://github.com/the-blue-alliance/the-blue-alliance-ios/wiki/Services#retry-service---retryserviceswift) will attempt to  download the latest React Native bundle from Firebase Cloud Storage periodically.

## Testing Local Code
Instructions for installing, building, debugging, and running the React Native code locally can be found in [the-blue-alliance-react repo](https://github.com/the-blue-alliance/the-blue-alliance-react). Any commands described here should be executed in the `subtrees/the-blue-alliance-react` folder.

### Testing a Debug Bundle
Local changes should be tested in debug mode the steps described in the [developing locally section](https://github.com/the-blue-alliance/the-blue-alliance-react#developing-locally).

### Testing a Production Bundle
You can build local changes with debug mode off and install in the Simulator or on a device by building the app using the Release build configuration. This is helpful when you're using a personal Firebase repo, you haven't setup Cloud Storage (ex: downloading from upstream will fail), and you want to test local code changes in a production configuration (dev mode off). This is the least-likely development scenario, and you probably want one of the other two options for testing.

1. Select the `The Blue Alliance` scheme in Xcode (make sure it's checked)
2. Click the scheme drop down and click `Edit Scheme`
3. Click the `Run` tab on the left bar
4. Click `Info` tab along the top
5. Change `Build Configuration` from `Debug` to `Release`
6. Click `Close` to close the Edit Scheme panel
7. Build and run the app on a simulator or device

It's recommended after building/running once using the Release configuration you change the build configuration back to Debug. This will keep your builds fast by not building for release when developing. The bundle installed during the Release configuration build (if not overwritten by a downloaded bundle) will exists on the device it was built on, even when using the Debug configuration for subsequent builds.

### Testing an Uploaded Bundle
If you're [using a personal Firebase instance](https://github.com/the-blue-alliance/the-blue-alliance-ios/wiki/Firebase-Setup) and want to test downloading a custom bundle, setup [setup Cloud Storage](https://github.com/the-blue-alliance/the-blue-alliance-ios/wiki/Firebase-Setup#setup-cloud-storage) and upload a [compressed/compiled bundle](https://github.com/the-blue-alliance/the-blue-alliance-react#building). Make sure you're [using your personal `GoogleService-Info.plist` file](https://github.com/the-blue-alliance/the-blue-alliance-ios/wiki/Firebase-Setup#configure-project).

## Pushing Code Changes
If you make changes to the React Native code inside of `the-blue-alliance-ios` repo and want to push them to an upstream `the-blue-alliance-react` fork, you can do this locally from this repo. This assumes you've [forked](https://help.github.com/articles/fork-a-repo/) [the-blue-alliance-react repo](https://github.com/the-blue-alliance/the-blue-alliance-react).

1. Add your forked project remote
	* `git remote add <REMOTE NAME> <YOUR FORK URL>`
2. Push your changes to your forked repo
	* `git subtree push --prefix=subtrees/the-blue-alliance-react <REMOTE NAME> <REMOTE BRANCH>`

An example of these steps would look like
```
$ git remote add zach-the-blue-alliance-react https://github.com/ZachOrr/the-blue-alliance-react.git
$ git subtree push --prefix=subtrees/the-blue-alliance-react zach-the-blue-alliance-react master
```

You can then open a [Pull Request](https://github.com/the-blue-alliance/the-blue-alliance-react/pulls) against `the-blue-alliance-react` repo.

## Updating React Native Code
Code changes from the `the-blue-alliance-react` repo must be pulled in to the the `the-blue-alliance-ios` repo.

```
$ git subtree add --prefix subtrees/the-blue-alliance-react https://github.com/the-blue-alliance/the-blue-alliance-react.git master --squash
$ git subtree pull --prefix subtrees/the-blue-alliance-react https://github.com/the-blue-alliance/the-blue-alliance-react.git master --squash
```