## Building the app
To build the app, we have to check first:
* You have *`my-release-key.keystore`* file under *android/app* folder. This key is stored in our **Drive** in the same folder than *Credenciales*.
* You have *`google-services.json`* file, same hints as previous one.
* *`api.js`* is pointing to Production helpo-api (www.helpo.com.ar)

After that, we have to make a change in *android/app/build.gradle*. Inside **defaultConfig tag** :
- **versionCode:** it is an incremental number. You have to add 1 because if two .apk with the same code are uploaded to the PlayStore the second one is going to be rejected.
- **versionName:** it represents a string with a version name. You should change it but there are no rules with this one.

Now we can compile:
1. Go to *android/* and run `./gradlew assembleRelease`.
2. If everything goes ok, go to *android/app/build/outputs/apk/* and we will find the new **apk**.
3. [Optional] We can try the new apk in the emulator running `react-native run-android --variant=release`.

## Deploying the app
To do this, we have to go to the [Google Play Console](https://play.google.com/apps/publish/).
- Go to *Versiones de la aplicación* and click on *Administrar*. Then, *Crear versión*.
- There we can upload the new apk, fill some information about this version and finally click on *Revisar*.
- Check if there is any warnings from Google Play Console and if everything is okay, confirm the new version. It will take a couple of hours before it is published.

