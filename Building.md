**NOTE: This guide is for those with at least some experience in developing Android applications (and some basic knowledge of what the Xposed Framework is). For a more detailed guide, visit [this wiki page](about:blank) (Coming soon!)**

This project was made/built in Android Studio 2.2 Preview 3 for Windows, which can be found [here](http://tools.android.com/download/studio/builds/2-2-preview-3). No other version has been tested as of now. If anyone can report success/failure on other Android Studio versions, feel free to write to jonathan.precise@jonathan-apps.com, or to make a pull-request.


***


## Known issues with Android Studio 2.2 Preview and FloatingWindows
### EditText (or anything with nine-patches) crashes in API 21 (Android 5.0), shows incorrectly in API 20 (Android 4.4 Kitkat) and below

#### Issue
Due to a [bug](https://code.google.com/p/android/issues/detail?id=210467) in Android Studio 2.2 Preview 1 - 3, if you decide to use it as your primary Android IDE, nine-patches will be shown incorrectly in Kitkat and below, and can crash Lollipop API 21. Lollipop API 22, Marshmallow, and Nougat seem unaffected. *This has been fixed since Andorid Studio 2.2 Preview 4. If you decide to update to this version, please report this as said above.*

#### Workaround
Make sure that you replace:

```gradle
classpath 'com.android.tools.build:gradle:2.2.0-alpha3'
```

with:
```gradle
classpath 'com.android.tools.build:gradle:2.2.0-alpha5'
```

in `${PATH_TO_YOUR_PROJECT}/build.gradle` (replacing `${PATH_TO_YOUR_PROJECT}` with the path to your projects).


### Instant Run

#### Issue
In Instant Run, the classes aren't included in the app itself, which will cause incompatibilities with Xposed.

#### Workaround
In Windows, go to `File -> Settings`. Afterwards, in `Build, Execution, Deployment` go to `Instant Run`, and uncheck everything.


***


## Building
Clone this repository with `git clone` or with your preferred Git frontend. GitHub Desktop works fine.

Open with Android Studio, and do a Gradle Build.