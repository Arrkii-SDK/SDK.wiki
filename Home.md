###Arrkii SDK

###V1.0.x
    
    

### Integration    
    
**Step 1**      
Before integrating the SDK, contect us to get your **Publisher ID** & **App ID**        
    
 
**Step 2**   
Include the SDK's jar(and any .so) file(s) to your porject & add the following code in your Manifest.xml           
1. All content in file: permissions.txt       
2. All content in file: components.txt
    
    
**Step 3**     
To integration the Arrkii SDK, simply just with 1 line of code in your **Application's** onCreate() method        

    
```java

 //Initialization the SDK
 //join your **Publisher ID** & **App ID** with "-" here
 //Sample：
 //Publisher ID：123456
 //App ID：123
 SDK.start(this,"123456-123");
    
```
     
    
    
### Code Obfuscation
    
> NOTE     
> If you need to obfuscation your code with proguard, please exclude all SDK classes like this:    
> and other jar files SDK needs    
     
```
-keep class com.nativedroid.** {*; } 
-keep interface com.nativedroid.** {*; } 
```
    
    
    
### Self Test  
After code integration, run your app & check logcat(No Filters), search for **"salvia loop"** ,if you can see this logcat, that means SDK has successful integrated.
     