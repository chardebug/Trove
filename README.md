# Trove
Trove is an application that allows users to easily organize and view video files. Unlike other media server applications, Trove is locally hosted and works offline, allowing you to access your video library without relying on a remote server or an internet connection.

Windows is the primary operating system for Trove. macOS and Linux compatibility is currently in development, but Trove has functionality on these platforms when built from source. Instructions for building Trove on these platforms are still being developed.

# Installation
Trove can be downloaded as an executable or built. Downloading as an executable is the easiest method, but will require a larger download and is currently only available for Windows x64. Building from source will be smaller, but may require downloading additional libraries to build.
## Windows
### Downloading the executable
To download the executable, find the package matching your operating system and architecture on Trove's GitHub Releases page and download the associated package.\
After downloading the zip file, unzip it, find the Trove executable, and run it to use Trove.\
Currently, the only available package is for Windows x64.
### Building from Source
The following dependencies are required to build Trove from source on Windows:
- .NET 10.0 SDK

After installing dependencies, clone Trove's GitHub repository OR download the "Source code" from one of the releases.

To build and run Trove, simply enter the following from Trove's directory:
```bash
dotnet run
```

## Linux
### Downloading the executable
Trove does not currently have a prebuilt executable available for Linux.
### Building from source
The following dependencies are required to build Trove from source on Linux:
- .NET 10.0 SDK
- VLC development libraries

The VLC development package name varies by distribution. Refer to your distribution's package manager for the appropriate package.

In addition to the dependencies, make sure you have any graphics drivers or multimedia codecs necessary for video support. Missing these may cause issues with playing some videos. Codec availability may vary by distribution. 

After installing dependencies, clone Trove's GitHub repository OR download the "Source code" from one of the releases.

To build and run Trove, simply enter the following from Trove's directory:
```bash
dotnet run
```

## macOS
macOS support is currently experimental. Trove has only been tested on an ARM-based Mac, where performance was reportedly poor. It may run better on a different architecture.
### Downloading the executable
Trove does not currently have an executable available for MacOS
### Building from source
The following dependencies are required to build Trove from source on MacOS:
- .NET 10.0 SDK
- VLC

After installing dependencies, clone Trove's GitHub repository OR download the "Source code" from one of the releases.

To build and run Trove, simply enter the following from Trove's directory:
```bash
dotnet run
```

# User Manual
Trove's UI was designed to be intuitive for those who have used similar applications before.
## Main Controls
### Uploading a video
To add a video, left-click the "+" button in the top-right corner of the application. This opens the "New Video" menu. Once in this menu, you must upload a video and title it. You may choose not to give the video a thumbnail; a placeholder image will be put in place of a thumbnail. You may exit this menu at any time using the "x" button in the top-right of this menu.

In the "New Video" menu:
- Upload Video: Select the "Upload Video" button to choose a video file from your file system.
- Upload Thumbnail: Select the "Upload Thumbnail" button to choose an image for your video's thumbnail.
- Title Video: Enter a title in the text field below the upload buttons.
- Add Video: Once you've provided the required information, select "Add Video" to add the video to Trove.

### Deleting a video
To delete a video, left-click the "Select" button in the top-left of the application. A square will appear in the top-left of each video's thumbnail. This can be canceled at any time by pressing "Cancel" in the top-left of the application. Left-click the box of each video you would like to delete, then press the delete button in the top-left of the application. After confirmation, these videos will be removed from Trove's database.

### Watching a video
To watch a video in Trove, left-click its thumbnail in Trove's main menu. This will open another window to view the video. This video can be paused or played using the button in the bottom left of the video window, and the slider across the bottom of the window can be used to navigate the video.

### Searching for a video
To search for a video in Trove, left-click inside the "Search by title..." bar across the top of the application. This will search for videos with titles matching the entered text as you type.


# Desktop Integration
## Making a Shortcut
This is currently only available when Trove is downloaded as an executable. All following instructions apply only to Windows.

To give Trove a shortcut, find Trove.exe in the folder you downloaded, right click it, and select "Create shortcut". The created shortcut will be named "Trove - Shortcut" but it can be safely renamed to anything, including "Trove". You can drag this shortcut to any file location you would like to be able to easily open Trove in, such as your desktop.

### Start Menu Shortcut
To give Trove a shortcut in the Windows Start Menu, press `Win + R` and enter "shell:programs". Placing a Trove shortcut in the folder that opens will give Trove a shortcut in the Windows Start Menu.
