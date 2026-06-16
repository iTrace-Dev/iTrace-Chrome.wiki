## Basic Usage
1) Open Chrome
1) Open the website to use during the study
1) Click on the extension icon
1) Click on Start Tracking
1) Use iTrace Core to Start Tracking
1) Use iTrace Core to Stop Tracking
1) Click on the extension icon, then click Write XML Data
1) Disconnect from the Core

## Before You Begin
The iTrace Chrome plugin requires iTrace Core v0.2.0 to be [downloaded](http://www.sdml.cs.kent.edu/itrace/alpha-0_2_0/iTrace-Core-Installer_v0-2-0.exe) and installed before you use the extension.

For help with installing the iTrace Chrome plugin, please read the [[[3] Installing the iTrace Chrome Plugin]] document for instructions.

A complete list of software required to operate the extension can be found below:

1) [iTrace Core](https://www.i-trace.org/pages/downloads)
1) [iTrace Chrome](https://www.i-trace.org/pages/downloads)
1) [Google Chrome](https://www.google.com/chrome/)


## After installing the iTrace Chrome Plugin Extension
After installing the Chrome plugin, it needs to be given access and also have the icon visible. This can be done using the following steps:
1) To the right of the Chrome address bar, click on the puzzle piece icon
1) Under the list of extensions, find and click the pin icon next to the iTrace-Chrome Plugin under the Access Requested section
1) Click on the name of iTrace-Chrome Plugin

## Connecting to iTrace Core
With the iTrace Core open, the iTrace Chrome Plugin can be connected by clicking the `Start` button found on the iTrace Chrome Plugin popup when the plugin icon is clicked. When the iTrace Chrome Plugin is successfully connected, the text below the Start button will change to `Connected To Core`.

**NOTE: iTrace Core must be running before attempting to connect the iTrace Eclipse Plugin and iTrace Core must be using the default websocket_port setting value (7007).**

## Starting and Stopping a Tracking Session
To start a tracking session, ensure that the iTrace Chrome Plugin is connected and then click the `Start Tracking` button on the iTrace Core application. While a session is active, the text below `Connected To Core` should state `Session Started`. When the session is complete, click `Stop Tracking` on the iTrace Core application. If you intend to start another tracking session, it is **necessary** to open a new tab in Chrome before beginning a new session in iTrace Core. A new session can be started by clicking `Start Tracking` again on iTrace Core.

## Downloading Chrome Data
When you are **completely** finished with data collection from your subject, confirm that the tracker has been stopped using the iTrace Core application, and then click 'Write XML Data' on the iTrace Chrome plugin. This will write the XML data to your downloads folder.

**NOTE: Two peculiarities should be noted about the downloading of iTrace Chrome data: First, if no elements were detected over the course of a session, instead of downloading an empty file, iTrace Chrome will instead opt not to commence the download. Second, on startup, when the plugin interface is opened, if the extension finds data that was not written in a previous session, it will automatically download that data.**

## Covered Websites

The list below describes websites where the current version of iTrace Chrome at the time of writing can be used. Note that iTrace Chrome can be extended to use any Chrome webpage, and the steps to do so are detailed in the section [[[5] Extending iTrace Chrome]].

As of the writing of this documentation, the following types of webpages can be used for iTrace Chrome (hyperlinks lead to examples of each webpage):

1. [Google Search Pages](https://www.google.com/search?client=opera-gx&q=Hello%2C+World!&sourceid=opera&ie=UTF-8&oe=UTF-8)
2. [GitHub Issue List Page](https://github.com/iTrace-Dev/iTrace-Core/issues)
3. GitHub Profile Page
4. [GitHub PR List Page](https://github.com/iTrace-Dev/iTrace-Chrome/pulls)
5. [GitHub PR Page](https://github.com/iTrace-Dev/iTrace-Chrome/pull/23)
6. [StackOverflow Questions Page](https://stackoverflow.com/questions/11227809/why-is-processing-a-sorted-array-faster-than-processing-an-unsorted-array)
7. [StackOverflow Search Page](https://stackoverflow.com/search?q=hello)
8. [BugZilla](https://bugzilla-dev.allizom.org/show_bug.cgi?id=1531965)
