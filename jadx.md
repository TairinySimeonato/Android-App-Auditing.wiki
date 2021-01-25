# decompiling
```
jadx -d [output_directory] [apk/dex file]
```
* use `-j [thread-count]` to speed this up. Default threads is 2.

``jadx -d $(pwd)/tmp $(pwd)/<name>.apk``