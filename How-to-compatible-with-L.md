OS Monitor - How to compatible with Android L?

> Please read "How to SU" (http://su.chainfire.eu/) first, there are many useful information that can help you to solve some problems.

* PIE security check <br />
Add "LOCAL_LDFLAGS += -pie" in your Android.mk and recompile it. If your binary need to run on Android 2.x, you must have to prepare a non-PIE binary, otherwise, it will crash.

* Change IPC mechanism <br />
If you are using "unix domain socket" to communicate with daemon, you need to replace it with local tcp socket, because SELinux won't allow it, and also remember to run with properly security context "u:r:system_app:s0"

* Execute your binary with root permission from /data/ 
You must change security context for binary, everything just works again! you just need to make sure that chcon runs with SELinux context "u:r:init:s0", it looks like below. 
```script
su chcon u:object_r:system_file:s0 "your_binary"  
su --context u:r:system_app:s0 -c "your_binary" 
````
I also paste example code on gist. https://gist.github.com/eolwral/f73ad66418060ee7b490

* Detect Android version for L <br />
I found a easy way to do it, you can check it's release name.
```java
if (Build.VERSION.RELEASE.equals("L")) {
  // L Preview
}
else {
  // Others
} 
```
