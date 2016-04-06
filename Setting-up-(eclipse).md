## Clone the repository

```
git clone https://github.com/jsettlers/settlers-remake.git
```

This should have created a new directory: `settlers-remake`

## Start eclipse

Download the [Eclipse IDE for Java Developers](https://www.eclipse.org/downloads/) and start it.

Select the `settlers-remake` directory as workspace

## Install plugins

We recommend installing a GIT-Plugin, Checkstyle, Findbugs.

Android currently still uses the [Android Developer Tools](http://developer.android.com/tools/help/adt.html)

## Import Projects

Select File->Import->Existing Projects into Workspace. Select all projects found in the `settlers-remake` directory.

## Run using Swing

In the project `jsettlers.main.swing`, find the class `SwingManagedJSettlers`. Run it.

## Run for Android

If you see compile errors, try re-compiling that project. Android is not always catching up with the resources created by our build process.

Then simply run the project `jsettlers.main.android` as android application.
