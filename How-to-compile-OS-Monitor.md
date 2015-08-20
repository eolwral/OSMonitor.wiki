## How to compile OS Monitor ? ##

***Notice: You should compile it with Android Stuido, Ecslipse isn't supported now***

#### Prerequisite ####
   * Android SDK
   * Android NDK
   * Android Studio 
   
   
#### Compile with 

1. Clone soruce code from GitHub

  ```
   git clone git@github.com:eolwral/OSMonitor.git
  ```

2. Pull all git submoudles

  ```
  cd OSMonitor
  git submodule update --init --recursive
  ```

3. Create a debug keystore 

  ```
  cd app
  keytool -genkeypair -alias androiddebugkey -keypass android -keystore debug.keystore -storepass android -dname "CN=Android Debug,O=Android,C=US" -validity 9999
  ```

4. Import the project with Android Studio
   
   [[Project.png]]

5. Setup the NDK 

   * Open Module Settings for the project
   * Setup the current NDK directory

   [[NDK.png]]

6. Compile the project with Android Studio 

***

**If you still have troubles when compiling project, please contact me.**