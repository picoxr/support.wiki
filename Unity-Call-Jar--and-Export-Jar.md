# Unity Call Jar description

## Compiling Environment:AndroidStudio 3.0 above

## Inherit the MainActivity method

### Export Jar Package

1.In app->libs import SDK assets/plugin/android path vractivity.jar, and right click vractivity.jar to select add as library

2.Inheritance UnityPlayerNativeActivityPico class,Add public static Activity unityActivity = null;

in oncreate add unityActivity = this;

3.Comment out the setContentView line

![](https://github.com/PicoSupport/PicoSupport/blob/master/Assets/01.png)

4.Add the following code on the app-> build.gradle root node, which is the same level as android and dependencies

```
task createJarDebug(type: Jar,dependsOn: ['build']) {
   "test"
    from 'build/intermediates/javac/debug/compileDebugJavaWithJavac/classes'
    include('**')
    exclude('**/R.class')
    exclude('**/R$*.class')
exclude('**/BuildConfig.class')
```

5.The input Terminal

```
gradlew createJarDebug
```

- You need to generate obfuscation package input  gradlew createJarDebug proguard

- If prompted build success, the package succeeds

- jar package path:app/build/libs/test.jar

  Copy to Unity engineer and tell them package name. Class name, interface name


### Call Jar Package

1.Export the Jar package and remember the package name of the Jar package. Class name, method name

2.Copy the Jar package to the Assets/Plugins/Android/ directory

![](https://github.com/PicoSupport/PicoSupport/blob/master/Assets/02.png)

3.Copy the picounityactivity.cs file to any directory of the project, such as Assets/

![](https://github.com/PicoSupport/PicoSupport/blob/master/Assets/03.png)

4.Modify the packageName property of the CurrentActivity() method in picounityactive. cs to the packageName of the Jar

![](https://github.com/PicoSupport/PicoSupport/blob/master/Assets/04.png)

5.In the script file, call the Jar package method by passing in the method name through the static method of PicoUnityActivity (see picounityactivity.cs for some overloaded methods).

![](https://github.com/PicoSupport/PicoSupport/blob/master/Assets/05.png)

![](https://github.com/PicoSupport/PicoSupport/blob/master/Assets/06.png)

## Non-inheriting the MainActivity method

### Export Jar Package

1.Create a new class and write your own method (here's how to create the file and update the media library)

![](https://github.com/PicoSupport/PicoSupport/blob/master/Assets/07.png)

2.Add the following code on the app-> build.gradle root node, which is the same level as android and dependencies

```
task createJarDebug(type: Jar,dependsOn: ['build']) {
    baseName "test"
    from 'build/intermediates/javac/debug/compileDebugJavaWithJavac/classes' 
    include('**')
    exclude('**/R.class')
    exclude('**/R$*.class')
    exclude('**/BuildConfig.class')
    exclude('**/MainActivity.class')
    exclude('**/MainActivity$*.class')
```

3.The input Terminal

```
gradlew createJarDebug
```

you need to generate the obtrusion package by typing gradlew createJarDebug proguard

If prompted build success, the package succeeds

Jar package path: app/build/libs/test.jar

Copy to Unity engineer and tell them package name. Class name, interface name

### Call Jar Package

1.Export the Jar package and remember the package name of the Jar package. Class name, method name

2.Copy the Jar package to Assets/Plugins/Android/ directory

3.Write scripts

The "package name. Class name" is used when obtaining the Jar package utility class, as shown in the figure below

### Note

1.If there is a dependent jar package in the android project that is not in the Unity project, you need to copy it to the Unity project

2.Components registered in the android project manifest file, such as service, receiver, etc., should also copy the declared permissions into the unity project manifest