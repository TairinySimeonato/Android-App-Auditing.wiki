# APK Container
* Android apps come in the APK format, which is really a ZIP file. In this file, there is a signature, the app code and all the resources used. This can be unzipped with any standard archive tool, if you rename to .zip. The **apktool** will aromatically unpack this more deeply.

# DEX files
* DEX files (Dalvick Executables) contain the compiled Java code for an Android Application. A DEX file can be disassembled with apktool to a format called **smali** and decompiled with **dex2jar** into Java.

1) dex2jar to translate dex files to jar files
2) jd-gui to view the java files in the jar

* Using dex2jar to transform the dex file in to a .class file, and then use a jar decompiler (such as the free jd-gui) to plain text java. 

# Manifest.xml
* Every application contain this file.
* The file contains key information regarding the name and version of the app, requested permissions, activities, intents, and more.
* apktool decodes this to a readable format
* Initially this is saved as a binary in the apk file.

# Resources
* An Android App has many resources from images and strings, to XML files which describes UI layouts. 

# Tools
### Android Studio 
* (https://developer.android.com/studio)
* This is the standard Android development environment
* You can build or run apps as an emulator

 ### Apktool
* Let you unpack and decode APK files to a readable format, which can be manipulated and rebuilt into a working application

### dex2jar
* translates APK or DEX file to a JAR, which can be later decompiled with JD-GUI.

### JD-GUI
* Decompile for Java .class and .jar files
* optimal for turning an APK into readable Java code after running dex2jar

# Burp Suite + CA certificate setup

### Proxy setup
    * Android Emulator
* For the Android emulator, proxy settings are located on the settings section on the "Extended controls" screen. 
* These can be set to localhost and the port Burp is listening on.
 






