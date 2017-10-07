### 1. Install NodeJS
```
# apt-get update
# apt-get install nodejs
# apt-get install npm
# ln -s /usr/bin/nodejs /usr/bin/node
```

### 2. Install Watchman
```
# apt-get install python-dev
# apt-get install automake
# apt-get install autoconf
$ git clone https://github.com/facebook/watchman.git
$ cd watchman
$ git checkout v4.5.0 # the latest stable release
$ ./autogen.sh
$ ./configure
$ make
# make install
```

### 3. Install react native
```
# npm install -g react-native-cli
```

### 4. Install flow
```
# npm install -g flow-bin
```

### 5. Create **Hello world**
```
$ react-native init AwesomeProject
$ cd AwesomeProject
$ react-native run-android
```
### 6. React Native 101
+ Change name app:https://stackoverflow.com/questions/38580858/how-to-change-display-name-of-an-app-in-react-native
```
IOS
Goto ios/<Appname>/Info.plist and edit the $(PRODUCT_NAME) to change the display name
<key>CFBundleName</key>
<string>$(PRODUCT_NAME)</string>

Android
Goto res/value/strings.xml and edit the APP_NAME to change the name
<string name="app_name">APP_NAME</string>
```

http://stackoverflow.com/questions/41181412/unable-to-build-react-native-2-project-to-phone
http://stackoverflow.com/questions/9350666/how-to-usb-connect-android-devices-with-adb-under-ubuntu
