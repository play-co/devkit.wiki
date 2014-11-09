### OS X

DevKit requires that you install a few dependencies first:

 * [node.js](http://nodejs.org/) v10 or higher
 * [git](http://git-scm.com/)

We recommend using [brew](http://brew.sh/) to install these if you do not have
them already.

### Optional Dependencies

Building games for iOS or Android requires installing the corresponding SDKs:

 * [Xcode](https://developer.apple.com/xcode/) - required for building games for
   iOS
 * [Android SDK](http://developer.android.com/sdk/index.html) - required for
   building games for Android
 * [Android NDK](https://developer.android.com/tools/sdk/ndk/index.html) -
   required for building games for Android
 * [Ant](http://ant.apache.org/manual/install.html) - required for building
   games for Android

NOTE: please ensure the apache build tools and ant are available in your path so
DevKit can find them when trying to build!

### Installing Devkit

Now, install devkit. NOTE: You may run into some weird errors if you don't own your
global `node_modules` folder.

    npm install -g devkit

### Usage
That's it! Run `devkit` to see the available commands.