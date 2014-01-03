The app consist of two parts. The app (obvious) and a backend service. The app is open sourced but the backend is not. The main reason for this is because it's using API:s provided by SL (Stockholm Public Transport) that is not allowed to be used without a contract with SL. The backend also groups some API calls, deals with caching and adds some functionality that is currently missing in the provided API:s.

### Installation

The project is built using Gradle. 

Before setting up the project make sure that the most recent development tools is installed.

From the Android SDK Manager install the Android Support Repository, Google Play Services & Google Repository found in the extras section.

If you are using Android Studio, make sure to update it to the most recent version.

For the Android Studio project to run properly, clone the project to a directory named sthlmtraveling-app.

    git clone git@github.com:johannilsson/sthlmtraveling.git sthlmtraveling-app

## API Key

To be able to contribute and or to compile and run the code your self you need to obtain an API key. To do this simple send an email to sthlmtraveling@markupartist.com with a line or two about your ideas for the project.

To compile the code a class named ApiConf needs to be created in the package `com.markupartist.sthlmtraveling.provider`. The boilerplate for this class is as follows;

``` java
package com.markupartist.sthlmtraveling.provider;
public class ApiConf {
    public static String KEY = "YOUR API KEY";
    public static String get(String s) {
        return s;
    }
    public static String apiEndpoint() {
        return "PATH TO ENDPOINT";
    }
}
```

## Forking and contributions

GitHub has some great articles on [how to get started with Git and GitHub](http://help.github.com/) and how to [fork a project](http://help.github.com/forking/). If you encounter any problems don't hesitate to ask me.

Contributers are recommended to fork the app on GitHub (but you don't have too). When done with your changes press Pull Request and write a simple explanation of your changes. I will then be notified to merge the changes to main branch.

For an introduction of how to keep your fork in sync refer to the GitHub tutorial [Syncing a fork](https://help.github.com/articles/syncing-a-fork).

One fix per commit. If say a a commit closes the open issue 12. Just add `closes #12` in your commit message to close this issue automagically.

All code that is contributed must be compliant with [Apache License 2.0](http://www.apache.org/licenses/LICENSE-2.0.html). Graphics can be under another license but the app must have permissions to use it.

### Code Style Guidelines

Contributers are recommended to follow the Android [Code Style Guidelines](http://source.android.com/source/code-style.html) with exception for line length that I try to hold to 80 columns where possible.

In short that is;

* Indentation: 4 spaces, no tabs.
* Line length: 80 columns
* Field names: Non-public, non-static fields start with m.
* Braces: Opening braces don't go on their own line.
* Acronyms are words: Treat acronyms as words in names, yielding XmlHttpRequest, getUrl(), etc.
* Consistency: Look at what's around you!

Have fun and remember we do this in our spare time so don't be to serious :)