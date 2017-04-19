## Example JNI
+ Tạo một file **HelloWorld**
```
public class HelloWorld {

  native void helloFromC();

  static {
    System.loadLibrary("ctest");
  }

  static public void main(String argv[]) {
    HelloWorld helloWorld = new HelloWorld();
    helloWorld.helloFromC();
  }
}
```
+ Compile file java
```
$ javac HelloWorld.java
```
+ Tạo một file header
```
$ javah HelloWorld
```
+ Tạo một file **ctest.c**
```
#include <jni.h>
#include <stdio.h>
#include "HelloWorld.h"

JNIEXPORT void JNICALL Java_HelloWorld_helloFromC
  (JNIEnv * env, jobject jobj)
{
    printf("Hello from C!\n");
}
```
+ Build lib
```
$ gcc -fPIC -o LIB_NAME.so -shared -I/usr/lib/jvm/jdk1.7.0_79/include -I/usr/lib/jvm/jdk1.7.0_79/include/linux C_FILE.c -lc
```

