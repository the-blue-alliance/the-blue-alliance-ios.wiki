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

Configure Project
---
This step assumes you've completed all of the steps from the [Setup guide](https://github.com/the-blue-alliance/the-blue-alliance-ios/wiki/Setup)

1. Open the workspace file (`the-blue-alliance-ios.xcworkspace`)
2. Click `the-blue-alliance-ios` project in the project navigator
3. On the left sidebar, under `Targets` click `The Blue Alliance`
3. Click the `General` tab along the top bar
4. Change `Bundle Identifier` to the bundle identifier you set during the [Setup Firebase](#setup-firebase) step
5. Overwrite the existing `GoogleService-Info.plist` is in the `the-blue-alliance-ios/the-blue-alliance-ios` folder with your newly downloaded `GoogleService-Info.plist`

![](https://i.imgur.com/VIg35af.png)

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