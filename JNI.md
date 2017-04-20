## Java Native Interface (JNI)
+ Java hỗ trợ tạo ra một tập các function **"interface"** sau đó các ngôn ngữ như C/C++ có thể implement các function đó và java chỉ việc gọi các function **"interface"**
+ Java cũng cấp **interface**,còn việc implement nội dung function có thể dùng ngôn ngữ C/C++ 

## Example JNI
+ Tạo một file **HelloWorld**
```
public class HelloWorld {

  native void helloFromC();

  static {
    System.load("LIB_PATH");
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
or JNI in packet
$ javac example/HelloJNI.java
```
+ Tạo một file header
  + Có một số options http://docs.oracle.com/javase/7/docs/technotes/tools/windows/javah.html
```
$ javah HelloWorld
or JNI in packet
$ javah -o FOLDER/FILE_NAME.h PACKET_NAME.CLASS_NAME 
or 
$ javah -d include example.HelloJNI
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

## Tham khảo
+ http://stuf.ro/calling-c-code-from-java-using-jni
+ https://www3.ntu.edu.sg/home/ehchua/programming/java/JavaNativeInterface.html
