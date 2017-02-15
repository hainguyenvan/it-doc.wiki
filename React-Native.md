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
