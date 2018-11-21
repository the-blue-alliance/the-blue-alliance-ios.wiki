Setup Firebase
---
1. Navigate to the [Firebase Console](https://console.firebase.google.com/u/0/)
2. Click `Add Project`
3. Enter a project name to work with - preferably something namespace'd to yourself (ex: `zach-tba-dev`)
4. After your project is done setting up, click your newly created project
5. On the landing page, click `Add Firebase to your iOS app`
6. Enter a locally namespaced bundle identifier (ex: `com.the-blue-alliance.tba.zach-tba-dev`)
7. Click `Register App`
8. Download the `GoogleService-Info.plist` (we'll use this in the [Configure Project](#configure-project) step)

Setup Realtime Database
---
The Blue Alliance uses Firebase’s [Realtime Database](https://firebase.google.com/docs/database/) feature to sync information about FMS data availability and “down” events in realtime to clients. You may want to simulate this in your app for testing.

1. Navigate to your Firebase project
2. Click `Database`, under `Develop` in the left hand toolbar
3. Create a Realtime Database - NOT a Cloud Firestore
4. For simplicity, when prompted to set security rules for your Realtime Database, select `Start in test mode`
5. Click `Enable`
6. Under the hierarchy in your database, click the `+` button to add key/values

Here’s an example of a configuration a Realtime Database where the FMS data feed is up, and one event (2018mike2) is offline.

![](https://i.imgur.com/av4j0JM.png)

Setup Cloud Storage
---
The Blue Alliance for iOS uses Firebase’s [Cloud Storage](https://firebase.google.com/docs/storage/) feature to pull React Native bundles dynamically. If you're debugging the React Native downloader, you'll want to setup Cloud Storage to mirror a production setup. Otherwise, you're better off skipping this step and using a locally compiled React Native bundle for testing.

1. Navigate to your Firebase project
2. Click `Storage`, under `Develop` in the left hand toolbar
3. Click `Get Started` on the Storage page
4. Click through whatever steps needed to get popups to go away
5. Click `Rules` along the top tab bar under the `Storage` title
6. Setup the `react-native` path to be publicly-readable (confirm the `react-native/ios.zip` path is publicly-readable by using the Simulator in the `Rules` section)
```
service firebase.storage {
  match /b/{bucket}/o {
    match /react-native/{allPaths=**} {
      allow read;
    }
  }
}
```
7. Click `Publish` to save your new rules

At this point, we need to create our file hierarchy and upload a React Native bundle to be downloaded. Before moving on, make sure to [build and compress a React Native bundle](https://github.com/the-blue-alliance/the-blue-alliance-react#building).

1. Click `Files` to go back to the file manager
2. Click the `Create Folder` button, name the new folder `react-native`, click `Add Folder`
3. Click the `react-native` folder
4. Click `Upload file` and upload your compressed React Native bundle (must be named `ios.zip`)

Configure Project
---
This step assumes you've completed all of the steps from the [Setup guide](https://github.com/the-blue-alliance/the-blue-alliance-ios/wiki/Setup)

1. Open the workspace file (`the-blue-alliance-ios.xcworkspace`)
2. Click `the-blue-alliance-ios` project in the project navigator
3. On the left sidebar, under `Targets` click `The Blue Alliance`
3. Click the `General` tab along the top bar
4. Change `Bundle Identifier` to the bundle identifier you set during the [Setup Firebase](#setup-firebase) step
5. Overwrite the existing `GoogleService-Info.plist` is in the `the-blue-alliance-ios/the-blue-alliance-ios` folder with your newly downloaded `GoogleService-Info.plist`

![](https://i.imgur.com/FGi5jNA.png)