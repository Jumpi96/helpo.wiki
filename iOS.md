Here i will add some problems that i have building and running iOS app and how i solved that.

* 'config.h' file not found
From helpo-mobile:
rm -rf node_modules/ && yarn cache clean && yarn install
node_modules/react-native/scripts/ios-install-third-party.sh

And then: yarn install


* Print: Entry, ":CFBundleIdentifier", Does Not Exist

If you run into this issue, it seems like the preferred workaround at this time is to do the following:
rm -rf ~/.rncache
Then run the run-ios command again, making sure it finishes:
react-native run-ios

OR 

In Xcode:
1.Go to File -> Project settings 2.Click the Advanced button 3.Select "Custom" and select "Relative to Workspace" in the pull down 4.Change "Build/Products" to "build/Build/Products" 5.click done, done


