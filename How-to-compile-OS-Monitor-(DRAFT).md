**Please follow steps like below**

1. Fetch all necessary projects from GitHub
 * OSMonitor - https://github.com/eolwral/OSMonitor
 * ActionBar Sherlock - https://github.com/JakeWharton/ActionBarSherlock

2. Import two projects with **Eclipse**. (Please install ADT, SDK and NDK first)
   * *you only need "actionbarsherlock" when you import from ActionBarSherlock directory.*
 
3. Add "actionbarsherlock" as a library.<br> [[Library.png]] 
  
4. Add a build step on your project settings or you can execute this batch file after you complied the project. <br> [[BuildStep.png]]
> If you are using Mac or Linux, please create a new shell script bases on "install_binary.bat", you must make sure all required binary have been moved to asset directory with current file name, otherwise it won't work.

5. Build all project and export your own APK.

***

**If you still have troubles when compiling project, please contact me.**