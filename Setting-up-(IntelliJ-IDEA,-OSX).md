## Clone the repository

```bash
git clone https://github.com/jsettlers/settlers-remake.git # clone the repository
cd settlers-remake                                         # change into the settlers remake folder
```

This should have created a new directory: `settlers-remake`

## Install Android SDK

```bash
brew install android # install SDK Manager
android              # start SDK Manager GUI
```
Install the following items
* Tools/Android SDK Build-tools version 19.1
* Android 4.4.2 (API 19)/SDK Platform
* Android 4.4.2 (API 19)/ARM EABI v7a System Image
* Android 4.4.2 (API 19)/Intel x86 Atom System Image
* Android 4.4.2 (API 19)/Google APIs (x86 System Image)
* Android 4.4.2 (API 19)/Google APIs
* Android 4.4.2 (API 19)/Glass Development Kit Preview
* Android 4.4.2 (API 19)/Sources for Android SDK
* Android 4.0.3 (API 15)/SDK Platform
* Android 4.0.3 (API 15)/ARM EABI v7a System Image
* Android 4.0.3 (API 15)/Intel x86 Atom System Image
* Android 4.0.3 (API 15)/MIPS System image
* Android 4.0.3 (API 15)/Google APIs
* Android 4.0.3 (API 15)/Sources for Android SDK

Create local.properties file in `settlers-remake` folder to tell IntelliJ IDEA where to find the Andoid SDK
```bash
echo "sdk.dir=/usr/local/opt/android-sdk" >> local.properties
```

## Start IntelliJ IDEA
Run the application once with Gradle to prepare the `settlers-remake` folder for IntelliJ IDEA

```bash
./gradlew run
```

Download the [IntelliJ IDEA Community Edition](https://www.jetbrains.com/idea/download/) and start it.

Click `Import Project`

Select `settlers-remake/build.gradle` and click `OK`

In `Import Project from Gradle` dialog click `OK`

In `Gradle Project Data to Import` dialog click `OK`

## Run using Swing

In the project jsettlers.main.swing, find the class SwingManagedJSettlers. Run it.

