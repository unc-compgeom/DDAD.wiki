Windows users should have to perform 4 steps if they want to use the DDAD Workbench.

1. Install the MSVC redistributable package.
1. Download a zip file from the website.
1. Extract the zip file.
1. Double-click the executable.

This guide makes no assumptions about what is already installed on their machines. We could use an installer to remove the burden of installing the MSVC package, but keeping deployments to a simple zip file lessens the learning curve for new developers.

##### Test Setup

I'm using VMWare in order to test each zip file I make to see if it will run on a clean install of Windows 7 x64 Home Premium.

##### Create the Zip

This uses absolute paths, but obviously you should substitute your own as appropriate.

* Create an empty folder that will house your executable and associated DLL files.
* Copy the release .exe into the folder. You do not need the manifest file.
* Go into C:\Qt\Qt5.1.1\5.1.1\msvc2010_opengl\bin 
* Copy any required DLLs and paste them next to the .exe in your new folder. If you are running into problems, just copy all of them in order to eliminate this step as a source of problems. Once you get everything working, you can prune out unnecessary DLLs using Dependency Walker. For the default test application, I needed: Qt5Core.dll, Qt5Gui.dll, Qt5Widgets.dll, and all of the dll's prefixed with "icu."
* Go into C:\Qt\Qt5.1.1\5.1.1\msvc2010_opengl\plugins\platforms
* Copy qwindows.dll and paste it in <your new folder>\platforms. You have to perform this step for all applications, even if you don’t know what plugins are or don’t think your application is using any.
* Compress your new folder.

##### Finding the Right Redistributable

It turns out that Qt packages the appropriate redistributable installer with itself. Instead of hunting around for it on the internet, just use theirs.

* Go into C:\Qt\Qt5.1.1\vcredist
* You should see something like vcredist_sp1_x86.exe.

##### Final Process for End Users

After uploading the zipped installation folder and the corresponding redistributable provided by Qt, the installation process on the VMWare Windows 7 x64 machine looked like the following.

1. Download vcredist_sp1_x86.exe.
1. Run the installer, using all default settings.
1. Download the zipped installation folder.
1. Unzip.
1. Double-click executable.

##### Notes

Getting this to work took me longer than expected, but that was due to two problems. First, having multiple Qt installations on my development machine must have resulted in me copying the wrong dll’s or using the wrong version of Qt Creator, or something. Uninstalling all versions of Qt, deleting the corresponding folders, then installing only the version I wanted to use made debugging much easier. Second, attempting to find the MSVC redistributable package on the web was difficult. It was never clear if I was downloading the right version; finding and using the one provided by Qt helped tremendously and worked the first time.