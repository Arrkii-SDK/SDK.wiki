###Arrkii SDK

###V1.0.x
    
    
**This document describes how to access Arrkii SDK for Android apps.**
   
   
### Integration    
    
**Step 1 Obtain Identity**      
Publisher ID is the identifier of a developer's identity in Arrkii's advertising platform. App ID is the unique identifier of a developer’s APP at Arrkii Developer Platform. Each app will have its own App_ID.          
    
 
**Step 2 Load the Arrkii SDK package & configure the AndroidManifest.xml file**   
Copy the SDK's jar(and any .so) file(s) to your Android project & configurate the Manifest.xml file by adding the following code:    
1. All content in file: permissions.txt    
2. All content in file: components.txt    
    
    
**Step 3 Initialization**     
To integrate the Arrkii SDK, simply add 1 line of code in your Application's onCreate() method to initialize the SDK.          

    
```java

 //Initialization the SDK
 SDK.start(this,"Publisher ID", "App ID");

    
```
     
    
    
### Obfuscate Code
    
> NOTE     
> If you need to obfuscate code, the rules for obfuscating are shown below: 
> A: Exclude all classes of Arrkii SDK when obfuscating;
> B: Below classes can add to proguard configuration:  
     
```
-keep class com.nativedroid.** {*; } 
-keep interface com.nativedroid.** {*; } 
```
    
    
    
### Self Test  
After finishing the integration, run your app & check the logcat(No Filters),if you can see the "salvia loop" logcat, this means the SDK has been successfully integrated.
     