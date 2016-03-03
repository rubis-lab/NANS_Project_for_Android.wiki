Reference : http://source.android.com/source/initializing.html

# Establishing a Build Environment
This section describes how to set up your local work environment to build the Android source files. You will need to use Linux or Mac OS. Building under Windows is not currently supported.

## Choosing a Branch
Some of the requirements for your build environment are determined by which version of the source code you plan to compile. See Build Numbers for a full listing of branches you may choose from. You may also choose to download and build the latest source code (called master), in which case you will simply omit the branch specification when you initialize the repository.

Once you have selected a branch, follow the appropriate instructions below to set up your build environment.

## Setting up a Linux build environment
These instructions apply to all branches, including master.

The Android build is routinely tested in house on recent versions of Ubuntu LTS (14.04), but most distributions should have the required build tools available. Reports of successes or failures on other distributions are welcome.

## Installing the JDK
The master branch of Android in the [Android Open Source Project (AOSP)](https://android.googlesource.com/) requires Java . On Ubuntu, use [OpenJDK](http://openjdk.java.net/install/).

**For Ubuntu >= 15.04**

Run the following:

    $ sudo apt-get update
    $ sudo apt-get install openjdk-8-jdk

**For Ubuntu <= LTS 14.04**

Please see the reference link.



