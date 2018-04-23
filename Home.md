Welcome to the Android-App-Auditing wiki!

# steps
* install app
* download app from phone onto computer (adb)
  * `pm list packages -f | grep <application name> # find application `

  * ???


# dynamic analysis
* setup burp proxy - use proxydroid android app
* setup drozer (ignore for now)
* frida (ignore for now)
* gdb == debugger (ignore for now)
* adb (ignore for now)

# static analysis
* disassemble app - get smali assembly with apktool
* decompile app - get java with jadx
