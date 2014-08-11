**Please follow steps like below**

1. Fetch all necessary projects from GitHub
 * OSMonitor - https://github.com/eolwral/OSMonitor
 * Android Support Library V7 Appcompat [Form Android SDK]
 * Volley - https://android.googlesource.com/platform/frameworks/volley
 * ColorPick Preference - https://github.com/eolwral/android-ColorPickerPreference

2. Import three projects with **Eclipse**. (Please install ADT, SDK and NDK first)
 
3. Add "android-support-v7-appcompat", "ColoPick Prefrence" and "Volley" as libraries.<br> [[Library.png]] 
  
4. Add a build step on your project settings or you can execute this batch file after you complied the project. <br> [[BuildStep.png]]
> If you are using Mac or Linux, please create a new shell script bases on "install_binary.bat", you must make sure all required binary move to asset directory with current file name, otherwise it won't work.

5. Build all project and export your own APK.

***

**If you still have troubles when compiling project, please contact me.**