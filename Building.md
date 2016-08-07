**NOTE: This guide is for those with at least some experience in developing Android applications (and some basic knowledge of what the Xposed Framework is). For a more detailed guide, visit [this wiki page](about:blank) (Coming soon!)**

This project should be built with the Android Studio 2.2 preview builds. The latest Android Studio 2.2 Preview 7 for Windows should work fine, which can be found [here](http://tools.android.com/download/studio/builds/2-2-preview-7). If, in any case, you can't install Preview 7, you can use Preview 3, that has also been tested and works. However we recommend to build with Preview 7 if possible, as it fixes numerous bugs in Preview 3.

If you already have Android Studio 2.X or 1.X on your computer, we recommend installing Android Studio Preview builds *alongside your stable build*.

*NOTE:*
If anyone can report success/failure on other Android Studio versions, feel free to write to jonathan.precise@jonathan-apps.com, or to make a pull-request.


***


## Known issues with Android Studio 2.2 Preview 7 and FloatingWindows
### Instant Run

#### Issue
In Instant Run, the classes aren't included in the app itself, which will cause incompatibilities with Xposed.

#### Workaround
In Windows, go to `File -> Settings`. Afterwards, in `Build, Execution, Deployment` go to `Instant Run`, and uncheck everything.


***


## Building
Clone this repository with `git clone` or with your preferred Git frontend. GitHub Desktop works fine.

Open with Android Studio, and do a Gradle Build. Then run the project on a (rooted) smartphone or tablet, and enjoy!