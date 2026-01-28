The following section describes the code that makes up iTrace Chrome's architecture. This section and the following section are useful for those with the intention of extending iTrace Chrome.

## User Interface

iTrace Chrome’s user interface consists of a single pop-up element accessible via Google Chrome’s extension manager. This pop-up serves three primary purposes: to allow the user to initiate the extension’s connection to iTrace Core, to show the current status of the extension’s connection to iTrace Core, and to provide a button for downloading session data after eye-tracking data collection is complete.

There are two files that make up the iTrace Chrome popup:

- `popup.html` — describes the appearance of the popup  
- `main.js` — describes the logic of the popup

## The Service Worker

Service workers in Chrome extensions are the primary means of handling events, and iTrace Chrome uses a service worker to handle incoming data from iTrace Core and perform the backend logic necessary to create the desired output data from Chrome.

All code related to the service worker is inside the file `background.js`. This file handles the following responsibilities:

- Initializes the extension to prepare for data collection. Previous session data that was not written is downloaded during this process. Variables are set to allow persistence of the service worker.
- Handles the logic necessary to start a session in the extension by connecting to iTrace Core and setting browser variables necessary for accurate data collection.
- Receives eye tracking coordinate data from iTrace Core and, after assuring that the data has been properly translated to the current Chrome tab's width and height, sends the data to the content scripts to receive element data.
- Stores element data after receiving it from a given content script, and handles the downloading of said data after formatting it into the session data structure.

## The Content Scripts

The content scripts are a collection of files responsible for identifying which element the user is currently looking at on a given webpage based off of an input of `(x, y)` screen coordinates and whether that element is an area of interest.

If an element is found to be an area of interest, the content script will return that element's title, as well as other any other descriptors that may be of interest to whoever is gathering data.

Each content script is page-specific, as the content script must have specific definitions for what it should look for inside an element to determine whether or not it is an area of interest. Each content script inside the extension files ends with the word `Coordinate`, such as `getBZCoordinate.js` for BugZilla, or `getGithubIssueListCoordinate.js` for GitHub issue lists.

## Architecture visualization

Below is a figure that simulates the overall workflow of the iTrace Chrome extension.

<img width="882" height="2584" alt="iTraceChromeArch5 drawio" src="https://github.com/user-attachments/assets/09bc093e-9cae-4670-9ce2-635b6d2e5bfd" />

