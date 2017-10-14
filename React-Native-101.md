### 1. Custom dialog
+ https://github.com/hectahertz/react-native-material-dialog
+ https://github.com/victoriafrench/react-native-dialogbox

### 2. Một số lỗi trong react native
+ Error: **The development server returned response error code: 500 in react-native**
```
Ref:
https://stackoverflow.com/questions/40800516/the-development-server-returned-response-error-code-500-in-react-native
Fix
1:- close the Terminal. 
2:- close the application in a device. And rebuild the application it will work.
```
+ Error **Building and installing the app on the device**
```
jax$  react-native run-android
Starting JS server...
Building and installing the app on the device (cd android && ./gradlew installDebug...

Could not install the app on the device, read the error above for details.
Make sure you have an Android emulator running or a device connected and have
set up your Android development environment:
https://facebook.github.io/react-native/docs/android-setup.html
Ref:
https://github.com/facebook/react-native/issues/8868
Fix:
$ chmod 755 android/gradlew
```
### 3. Get dữ liệu từ API
+ GET
```
fetch("http://192.168.100.4/myshop/api/index.php").then((response) => response.json()).then((responseJson) => {
            console.log(responseJson);
            this.setState({
                dataSource: this.state.dataSource.cloneWithRows(responseJson)
            });
        }).catch((error) => {
            console.log(error);
        });
```
+ POST
```
fetch("http://192.168.100.4/myshop/api/demo101.php", {
            method: 'POST',
            headers: {
                'Accept': 'application/json',
                'Content-Type': 'application/json',
            },
            body: JSON.stringify({
                'num1': this.state.num1,
                'num2': this.state.num2,
            })
        }).then((response) => response.json()).then((responseJson) => {
            console.log(responseJson);
            this.setState({
                result: responseJson.value
            });
        }).catch((error) => {
            console.log(error)
        });
```
### 4. Tạo Slide Menu
+ Install lib
```
$ npm install --save react-native-drawer
```
+ Ex:
```
import React, {Component} from 'react';
import {
    View,
    Text,
    StyleSheet,
    TouchableOpacity
} from 'react-native';

import Drawer from 'react-native-drawer'

export default class DemoSlideMenu extends Component {
    closeControlPanel = () => {
        this._drawer.close()
    };
    openControlPanel = () => {
        this._drawer.open()
    };

    render() {
        return (
            <Drawer
                openDrawerOffset={0.3}
                tapToClose={true}
                ref={(ref) => this._drawer = ref}
                content={
                    <View style={{flex: 1, backgroundColor: 'yellow'}}>
                        <Text>Left menu</Text>
                    </View>
                }>
                <View style={{flex: 1, backgroundColor: 'red'}}>
                    <TouchableOpacity onPress={this.openControlPanel.bind(this)}>
                        <Text>Open menu</Text>
                    </TouchableOpacity>
                </View>
            </Drawer>
        );
    }
}
```
+ Ref: https://github.com/root-two/react-native-drawer
### 5. Tạo một tabbar
+ Install lib
```
$ import TabNavigator from 'react-native-tab-navigator'
```
+ Ex:
```
import React, {Component} from 'react';
import {
    View,
    Text,
    StyleSheet,
    TouchableOpacity,
    Image
} from 'react-native';

import TabNavigator from 'react-native-tab-navigator';

export default class DemoTabbar extends Component {
    constructor(props) {
        super(props);
        this.state = {
            selectedTab: 'home'
        }
        homeBlack = require('../icon/home_black.png');
        homeGreen = require('../icon/home_green.png');
    }

    render() {
        return (
            <TabNavigator>
                <TabNavigator.Item
                    selected={this.state.selectedTab === 'home'}
                    title="Home"
                    badgeText="1"
                    renderIcon={() => <Image source={homBlack}/>}
                    renderSelectedIcon={() => <Image source={homeGreen}/>}
                    onPress={() => this.setState({selectedTab: 'home'})}>
                    <View style={{backgroundColor: 'yellow', flex: 1}}></View>
                </TabNavigator.Item>
                <TabNavigator.Item
                    selected={this.state.selectedTab === 'shop'}
                    title="Shop"
                    onPress={() => this.setState({selectedTab: 'shop'})}>
                    <View style={{backgroundColor: 'red', flex: 1}}></View>
                </TabNavigator.Item>
            </TabNavigator>
        );
    }
}
```
+ Ref: https://github.com/happypancake/react-native-tab-navigator

### 6. Tạo một navigator
+ Ref:https://github.com/dayitv89/react-native-stacknavigator-demo/blob/master/index.ios.js

### 7. Demo Swiper
+ Install
```
$ npm i react-native-swiper --save
```
```
import React, {Component} from 'react';
import {View, Text, Image} from 'react-native';
import Swiper from 'react-native-swiper';

import styles from './HomeStyle';
import appStyles from '../../../AppStyle';

import Constants from '../../../Constants';

import imgLittle from '../../../../media/tmp/little.jpg';
import imgMaxi from '../../../../media/tmp/maxi.jpg';
import imgMidi from '../../../../media/tmp/midi.jpg';
import imgParty from '../../../../media/tmp/party.jpg';

export default class Category extends Component {
    render() {
        return (
            <View style={[appStyles.whiteBackgroundColor, styles.categoryContainer]}>
                <View style={styles.categoryWrapTxt}>
                    <Text style={appStyles.txtCategory}>{Constants.CATEGORY}</Text>
                </View>
                <Swiper style={styles.categorySwiper}>
                    <Image source={imgLittle} style={styles.categoryImg}>
                        <Text style={styles.categoryTxt}>Lite Dress</Text>
                    </Image>
                    <Image source={imgMaxi} style={styles.categoryImg}>
                        <Text style={styles.categoryTxt}>Maxi Dress</Text>
                    </Image>
                    <Image source={imgMidi} style={styles.categoryImg}>
                        <Text style={styles.categoryTxt}>Midi Dress</Text>
                    </Image>
                    <Image source={imgParty} style={styles.categoryImg}>
                        <Text style={styles.categoryTxt}>Party Dress</Text>
                    </Image>
                </Swiper>
            </View>
        );
    }
}
```
+ EX:
+ Ref:https://github.com/leecade/react-native-swiper
