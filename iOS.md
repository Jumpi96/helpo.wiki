Here I will add some problems that I have building and running iOS app and how I solved them.

# First of all you have to open on Xcode helpoMobile.xcworkspace at /ios

Ok, I think I have a temporary fix to get React Native to work with Xcode 10—change the shared project settings (or shared workspace settings if you're also using Cocoapods) to use the "Legacy Build System". File->Project/Workspace Settings->Build System: Legacy Build System.

It's (not really) surprising that Facebook hasn't fixed this in the months that have passed since WWDC18. Good luck, everyone.

EDIT: This issue didn’t always happen in Xcode on the Mac. It regularly failed when I pushed to a CI system like BuddyBuild.



# * `'config.h' file not found`

From helpo-mobile:
``` bash
rm -rf node_modules/ && yarn cache clean && yarn install
node_modules/react-native/scripts/ios-install-third-party.sh
yarn install
```


* `Print: Entry, ":CFBundleIdentifier", Does Not Exist`

  * If you run into this issue, it seems like the preferred workaround at this time is to do the following:
`rm -rf ~/.rncache`

  * Then run the run-ios command again, making sure it finishes:
`react-native run-ios`

OR 

  * In Xcode:
1. Go to File -> Project settings 
2. Click the Advanced button 
3. Select "Custom" and select "Relative to Workspace" in the pull down 
4. Change "Build/Products" to "build/Build/Products" 5.click done, done