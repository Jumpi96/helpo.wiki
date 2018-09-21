Here I will add some problems that I have building and running iOS app and how I solved them.

* `'config.h' file not found`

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

Captura de pantalla 2018-09-21 a la(s) 12.54.49.png