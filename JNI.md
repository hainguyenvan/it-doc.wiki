## Java Native Interface (JNI)
+ Java hỗ trợ tạo ra một tập các function **"interface"** sau đó các ngôn ngữ như C/C++ có thể implement các function đó và java chỉ việc gọi các function **"interface"**
+ Java cũng cấp **interface**,còn việc implement nội dung function có thể dùng ngôn ngữ C/C++ 

## Example JNI
+ Create file **HelloWorld**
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
+ Create file header
  + Selector options http://docs.oracle.com/javase/7/docs/technotes/tools/windows/javah.html
```
$ javah HelloWorld
or JNI in packet
$ javah -o FOLDER/FILE_NAME.h PACKET_NAME.CLASS_NAME 
or 
$ javah -d include example.HelloJNI
```
+ Create file **ctest.c**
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
+ Build lib **so**
```
$ gcc -fPIC -o LIB_NAME.so -shared -I/usr/lib/jvm/jdk1.7.0_79/include -I/usr/lib/jvm/jdk1.7.0_79/include/linux C_FILE.c -lc
```

## Example JNI Passing Primitives
+ Create file **TestJNIPrimitive.java**
```
public class TestJNIPrimitive {

  static {
    System.load("/home/user1/Project/tmp/jni-example/src/include/libtestjniprimitive.so");
  }

  private native double average(int num1, int num2);

  public static void main(String[] args) {
    System.out.println("In Java, the average is : " + new TestJNIPrimitive().average(3, 2));
  }
}
```
+ Run command **compile**
+ Create file **testjniprimitive.c**
```
#include <jni.h>
#include <stdio.h>
#include "example_TestJNIPrimitive.h"

JNIEXPORT jdouble JNICALL Java_example_TestJNIPrimitive_average
  (JNIEnv *env, jobject thisObj, jint num1, jint num2){
  jdouble result;
  printf("In C, the numbers are %d and %d \n", num1, num2);
  result = ((jdouble)num1 + num2)/ 2.0;
  return result;
}
```

## Example JNI Callback Instance Methods and Static Methods
+ C/C++ call function Java
+ **JNI Program - TestJNICallBackMethod.java**
```
public class TestJNICallBackMethod {
  static {
    System.load("/home/user1/Project/tmp/jni-example/src/include/libtestjnicallbackmethod.so"); // myjni.dll (Windows) or libmyjni.so (Unixes)
  }

  // Declare a native method that calls back the Java methods below
  private native void nativeMethod();

  // To be called back by the native code
  private void callback() {
    System.out.println("In Java");
  }

  private void callback(String message) {
    System.out.println("In Java with " + message);
  }

  private double callbackAverage(int n1, int n2) {
    return ((double)n1 + n2) / 2.0;
  }

  // Static method to be called back
  private static String callbackStatic() {
    return "From static Java method";
  }

  // Test Driver
  public static void main(String args[]) {
    new TestJNICallBackMethod().nativeMethod();
  }
}
```
+ **C Implementation - TestJNICallBackMethod.c**
```
#include <jni.h>
#include <stdio.h>
#include "TestJNICallBackMethod.h"
 
JNIEXPORT void JNICALL Java_TestJNICallBackMethod_nativeMethod
          (JNIEnv *env, jobject thisObj) {
 
   // Get a class reference for this object
   jclass thisClass = (*env)->GetObjectClass(env, thisObj);
 
   // Get the Method ID for method "callback", which takes no arg and return void
   jmethodID midCallBack = (*env)->GetMethodID(env, thisClass, "callback", "()V");
   if (NULL == midCallBack) return;
   printf("In C, call back Java's callback()\n");
   // Call back the method (which returns void), baed on the Method ID
   (*env)->CallVoidMethod(env, thisObj, midCallBack);
 
   jmethodID midCallBackStr = (*env)->GetMethodID(env, thisClass,
                               "callback", "(Ljava/lang/String;)V");
   if (NULL == midCallBackStr) return;
   printf("In C, call back Java's called(String)\n");
   jstring message = (*env)->NewStringUTF(env, "Hello from C");
   (*env)->CallVoidMethod(env, thisObj, midCallBackStr, message);
 
   jmethodID midCallBackAverage = (*env)->GetMethodID(env, thisClass,
                                  "callbackAverage", "(II)D");
   if (NULL == midCallBackAverage) return;
   jdouble average = (*env)->CallDoubleMethod(env, thisObj, midCallBackAverage, 2, 3);
   printf("In C, the average is %f\n", average);
 
   jmethodID midCallBackStatic = (*env)->GetStaticMethodID(env, thisClass,
                                 "callbackStatic", "()Ljava/lang/String;");
   if (NULL == midCallBackStatic) return;
   jstring resultJNIStr = (*env)->CallStaticObjectMethod(env, thisClass, midCallBackStatic);
   const char *resultCStr = (*env)->GetStringUTFChars(env, resultJNIStr, NULL);
   if (NULL == resultCStr) return;
   printf("In C, the returned string is %s\n", resultCStr);
   (*env)->ReleaseStringUTFChars(env, resultJNIStr, resultCStr);
}
```
+ Get **methodID**
```
jmethodID midCallBackStr = (*env)->GetMethodID(env, thisClass,"FUNCTION_NAME", "SIGNATURE");
```
+ Get signature **function**
```
$ javap -s -p TestJNICallBackMethod

public class example.TestJNICallBackMethod {
  public example.TestJNICallBackMethod();
    Signature: ()V

  private native void nativeMethod();
    Signature: ()V

  private void callback();
    Signature: ()V

  private void callback(java.lang.String);
    Signature: (Ljava/lang/String;)V

  private double callbackAverage(int, int);
    Signature: (II)D

  private static java.lang.String callbackStatic();
    Signature: ()Ljava/lang/String;

  public static void main(java.lang.String[]);
    Signature: ([Ljava/lang/String;)V

  static {};
    Signature: ()V
}
```
+ Type Signature

Type Signature | Java Type
---------------|------------
Z|boolean
B|byte
C|char
S|short
I|int
J|long
F|float
D|double

## References
+ http://docs.oracle.com/javase/1.5.0/docs/guide/jni/spec/types.html#wp276
+ http://stuf.ro/calling-c-code-from-java-using-jni
+ https://www3.ntu.edu.sg/home/ehchua/programming/java/JavaNativeInterface.html
