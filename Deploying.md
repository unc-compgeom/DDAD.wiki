![Deploying](http://cs.unc.edu/~freeman/DDAD/media/deploying.png)

Deploying refers to the process of bundling together the workbench executable with its dependencies for download by non-developers. Windows users should perform 4 steps to use the DDAD Workbench.

1. Install the MSVC redistributable package.
1. Download a zip file from the website.
1. Extract the zip file.
1. Double-click the executable.

This guide makes no assumptions about what is already installed. We could use an installer to remove the burden of installing the MSVC package, but keeping deployments to a simple zip file minimizes the barrier for new developers.

##### Test Setup

In order to properly test whether your deployment will work as expected, it is advisable to simulate the target user's machine and attempt to follow the installation directions listed below. In particular, since we assume a blank-slate installation, using VMWare to create a clean install of Windows 7 x64 Home Premium is an easy way to verify the build and instructions. 

Outside of advanced user analysis, assuming a blank slate install is about the best we can do. In practice, users will have a variety of other software installed that may cause conflicts with the software required to run the workbench. These sorts of problems should be logged and documented.

##### Create the Zip

These instructions use absolute paths; please substitute your own as appropriate.

* Create an empty folder that will house your executable and associated DLL files.
* Copy the release .exe into the folder. You do not need the manifest file.
* Go into C:\Qt\Qt5.1.1\5.1.1\msvc2010_opengl\bin 
* Copy any required DLLs and paste them next to the .exe in your new folder. (If you encounter problems, copy all of them to ensure this step is not a source of problems. Once you get everything working, you can prune out unnecessary DLLs using Dependency Walker. For the default test application, I needed: Qt5Core.dll, Qt5Gui.dll, Qt5Widgets.dll, and all dll's prefixed with "icu.")
* Go into C:\Qt\Qt5.1.1\5.1.1\msvc2010_opengl\plugins\platforms
* Copy qwindows.dll and paste it in <your new folder>\platforms. You have to perform this step for all applications, even if you don’t know what plugins are or don’t think your application is using any.
* Compress your new folder.

##### Finding the Right Redistributable

Qt packages an appropriate redistributable installer with itself. Instead of hunting around for it on the internet, we can provide users with Qt's to install. 

* Go into C:\Qt\Qt5.1.1\vcredist
* You should see something like vcredist_sp1_x86.exe.
* Provide this file for users to install, as a separate download.

##### Final Process for End Users

After uploading the zipped installation folder and the corresponding redistributable provided by Qt, the installation process on the VMWare Windows 7 x64 machine looks like the following.

1. Download vcredist_sp1_x86.exe.
1. Run the installer, using all default settings.
1. Download the zipped installation folder.
1. Unzip.
1. Double-click executable.

##### Notes

Getting this to work took me longer than expected due to two problems. First, I had multiple Qt installations on my development machine, which must have resulted in me copying the wrong dll’s or using the wrong version of Qt Creator, or something. Uninstalling all versions of Qt, deleting the corresponding folders, then installing only the version I wanted to use made debugging much easier. Second, I had difficulty finding the right version of the MSVC redistributable package on the web. Using the one provided by Qt helped tremendously; it worked the first time.