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
+ Ref:https://github.com/leecade/react-native-swiper

### 7. Taọ một List View Grid
Ex:
```
import React, {Component} from 'react';
import {
    StyleSheet,
    Text,
    View,
    Image,
    ListView,
    Dimensions
} from 'react-native';

const {height, width} = Dimensions.get('window');

export default class DemoGrid extends Component {
    constructor(props) {
        super(props);
        data = [
            {
                "title": "'Hôn thê tin đồn' của Cường Đô La nóng bỏng cỡ nào?",
                "description": "Đàm Thu Trang, cái tên thường xuyên được nhắc cùng Cường Đô La thời gian gần đây, có hình thể rất gợi cảm.",
                "link": "http://vietnamnet.vn/vn/giai-tri/the-gioi-sao/hon-the-tin-don-cua-cuong-do-la-nong-bong-co-nao-402819.html",
                "pubDate": "08/10/2017 (GMT+7)",
                "image": "http://imgs.vietnamnet.vn/Images/2017/10/05/13/20171005134731-ava.jpg"
            },
            {
                "title": "NSND Lan Hương bức xúc vì diễn viên Quốc Tuấn bị gọi là Chí Phèo",
                "description": "Dẫn link bài viết diễn viên Quốc Tuấn bị lãnh đạo mới của Hãng phim truyện Việt Nam gọi là Chí Phèo trên trang cá nhân, NSND Lan Hương tỏ ra vô cùng bức xúc",
                "link": "http://vietnamnet.vn/vn/giai-tri/phim/nsnd-lan-huong-buc-xuc-vi-dien-vien-quoc-tuan-bi-goi-la-chi-pheo-403361.html",
                "pubDate": "08/10/2017 (GMT+7)",
                "image": "http://imgs.vietnamnet.vn/Images/2017/10/08/09/20171008091316-photo-1-1506170106391.jpg"
            },
            {
                "title": "HHHV 2017: Phạm Hương bực mình vì nhiều thí sinh vô kỷ luật",
                "description": "&#160;Mai Ngô tỏ thái độ bất mãn khi Hoa hậu Phạm Hương nhắc nhở vì tự ý bỏ đi lúc đang tập luyện.",
                "link": "http://vietnamnet.vn/vn/giai-tri/thoi-trang/hhhv-2017-pham-huong-buc-minh-vi-nhieu-thi-sinh-vo-ky-luat-403346.html",
                "pubDate": "08/10/2017 (GMT+7)",
                "image": "http://imgs.vietnamnet.vn/Images/2017/10/08/07/20171008073329-1.jpg"
            },
            {
                "title": "Quang Hà quỳ gối xin Hoài Linh tha thứ",
                "description": "Quang Hà đã phải quỳ gối xuống xin lỗi Hoài Linh vì trót lăng nhăng sau ngày cưới",
                "link": "http://vietnamnet.vn/vn/giai-tri/di-san-my-thuat-san-khau/quang-ha-quy-goi-xin-hoai-linh-tha-thu-403344.html",
                "pubDate": "08/10/2017 (GMT+7)",
                "image": "http://imgs.vietnamnet.vn/Images/2017/10/08/07/20171008072832-cliphoailinh.jpg"
            },
            {
                "title": "Những biến cố cay đắng đầy nước mắt trong đời danh ca Thanh Hà",
                "description": "Ca sĩ Thanh Hà dù sở hữu sự nghiệp vững vàng nhưng chuyện đời lại lận đận. Ngoài 40 mới biết mẹ ruột là ai, yêu người kém 12 tuổi&#160;Thanh Hà vẫn tiết lộ còn day dứt mãi chuyện ly hôn chồng từ tuổi 28",
                "link": "http://vietnamnet.vn/vn/giai-tri/truyen-hinh/nhung-bien-co-cay-dang-day-nuoc-mat-trong-doi-danh-ca-thanh-ha-402852.html",
                "pubDate": "08/10/2017 (GMT+7)",
                "image": "http://imgs.vietnamnet.vn/Images/2017/10/06/13/20171006135024-a.jpg"
            },
            {
                "title": "Nam người mẫu tự tử ở tuổi 22",
                "description": "Người mẫu Lee Ui Soo đã qua đời ngày 6/10. Nguyên nhân dẫn đến cái chết được xác định là tự tử",
                "link": "http://vietnamnet.vn/vn/giai-tri/the-gioi-sao/nam-nguoi-mau-tu-tu-o-tuoi-22-403392.html",
                "pubDate": "08/10/2017 (GMT+7)",
                "image": "http://imgs.vietnamnet.vn/Images/2017/10/08/15/20171008151021-1.jpg"
            },
            {
                "title": "Hoàng Thùy Linh giờ ra sao sau scandal chấn động showbiz 10 năm trước?",
                "description": "Hoàng Thùy Linh giờ đây đã trưởng thành sau nhiều hào quang xen lẫn nước mắt kể từ khi clip cá nhân của cô xuất hiện trên mạng đã làm thay đổi hoàn toàn sự nghiệp của cô gái sinh năm 1988",
                "link": "http://vietnamnet.vn/vn/giai-tri/the-gioi-sao/hoang-thuy-linh-gio-ra-sao-sau-scandal-chan-dong-showbiz-10-nam-truoc-402951.html",
                "pubDate": "07/10/2017 (GMT+7)",
                "image": "http://imgs.vietnamnet.vn/Images/2017/10/05/22/20171005221931-hoang-thuy-linh-2.jpg"
            },
            {
                "title": "Tố Hoa ẵm ''mưa'' giải thưởng đêm chung kết Sao Mai 2017",
                "description": "Với phần trình bày xuất sắc, Đỗ Tố Hoa là thí sinh nổi trội và ẵm 3 giải trong đêm chung kết Sao Mai 2017. Nữ thí sinh được cả thanh lẫn sắc hứa hẹn sẽ là nhân tố đầy triển vọng trong làng ca nhạc Việt trong tương lai",
                "link": "http://vietnamnet.vn/vn/giai-tri/nhac/to-hoa-am-mua-giai-thuong-dem-chung-ket-sao-mai-2017-403335.html",
                "pubDate": "08/10/2017 (GMT+7)",
                "image": "http://imgs.vietnamnet.vn/Images/2017/10/08/01/20171008011351-tohoa3.jpg"
            },
            {
                "title": "‘Nổi da gà’ với giọng hát y hệt Hồ Ngọc Hà của hotboy lai",
                "description": "Ở tập 1 Giọng ải giọng ai mùa 2, giọng ca biến hóa khôn lường, lúc trầm lúc cao vút, giống hệt Hồ Ngọc Hà của chàng trai lai 3 dòng máu đã khiến ban giám khảo và khán giả ngơ ngác",
                "link": "http://vietnamnet.vn/vn/giai-tri/truyen-hinh/noi-da-ga-voi-giong-hat-y-het-ho-ngoc-ha-cua-hotboy-lai-403322.html",
                "pubDate": "08/10/2017 (GMT+7)",
                "image": "http://imgs.vietnamnet.vn/Images/2017/10/08/10/20171008102521-3.jpg"
            },
            {
                "title": "Lại Văn Sâm bỏ qua sĩ diện vì siêu đầu bếp nhí",
                "description": "&#160;Dù là người giữ sĩ diện, Lại Văn Sâm không thể cưỡng nổi trước món ăn hấp dẫn của siêu đầu bếp nhí 7 tuổi đến từ Ấn Độ và ăn ngấu nghiến trên sóng truyền hình",
                "link": "http://vietnamnet.vn/vn/giai-tri/truyen-hinh/lai-van-sam-bo-qua-si-dien-vi-sieu-dau-bep-nhi-403324.html",
                "pubDate": "08/10/2017 (GMT+7)",
                "image": "http://imgs.vietnamnet.vn/Images/2017/10/07/21/20171007214810-ava.jpg"
            },
            {
                "title": "MC Hạnh Phúc phải nhập viện trước khi lên sóng trực tiếp",
                "description": "Tin tức sao Việt ngày 8/10: MC Hạnh Phúc đăng tải dòng trạng thái chia sẻ tình trạng sức khỏe của mình trên trang cá nhân. Nam MC lo lắng vì anh phải nhập viện trước hôm dẫn chương trình trực tiếp.",
                "link": "http://vietnamnet.vn/vn/giai-tri/the-gioi-sao/mc-hanh-phuc-phai-nhap-vien-truoc-khi-len-song-truc-tiep-403330.html",
                "pubDate": "08/10/2017 (GMT+7)",
                "image": "http://imgs.vietnamnet.vn/Images/2017/10/08/06/20171008064909-mc-hanh-phuc-19815-1439953640480.jpg"
            },
            {
                "title": "Đặng Thu Thảo: Cô gái thuần nông, thợ trang điểm thành cô dâu tỷ phú",
                "description": "Đặng Thu Thảo từng có gia cảnh khó khăn, bản thân bươn trải nhiều nghề. Nhưng 5 năm sau ngày đăng quang hoa hậu, cô đã trở thành \"đại gia của chính mình\" và là dâu con nhà tỷ phú",
                "link": "http://vietnamnet.vn/vn/giai-tri/the-gioi-sao/dang-thu-thao-co-gai-thuan-nong-tho-trang-diem-thanh-co-dau-ty-phu-403315.html",
                "pubDate": "07/10/2017 (GMT+7)",
                "image": "http://imgs.vietnamnet.vn/Images/2017/10/07/20/20171007204530-hoa-hau-dang-thu-thao-dep-khong-tuong-trong-tiec-cuoi-1.jpg"
            },
            {
                "title": "Phương Thanh, Siu Black nối lại tình xưa",
                "description": "Đã từng tuyên bố 'không ở bên Siu Black' nữa sau khi bị cho là \"ăn chặn tiền\" &#160;thế nhưng Phương Thanh lại vô cùng tình cảm bên hoạ mi núi rừng trong show ca nhạc của ca sĩ Quang Hà.",
                "link": "http://vietnamnet.vn/vn/giai-tri/nhac/phuong-thanh-siu-black-noi-lai-tinh-xua-403334.html",
                "pubDate": "08/10/2017 (GMT+7)",
                "image": "http://imgs.vietnamnet.vn/Images/2017/10/08/07/20171008065922-siu-black.jpg"
            },
            {
                "title": "Huyền My diện đầm xẻ đùi vàng rực khoe chân dài miên man",
                "description": "Huyền My diện bộ đầm xẻ vàng rực, vô cùng nổi bật và xinh đẹp.",
                "link": "http://vietnamnet.vn/vn/giai-tri/thoi-trang/huyen-my-dien-dam-xe-dui-vang-ruc-khoe-chan-dai-mien-man-403356.html",
                "pubDate": "08/10/2017 (GMT+7)",
                "image": "http://imgs.vietnamnet.vn/Images/2017/10/08/08/20171008085543-avahuyenmy.jpg"
            },
            {
                "title": "Xúc động thí sinh Giọng hát Việt nhí hát về trẻ ung thư",
                "description": "Học trò đội Hương Tràm - Tiên Cookie lấy nước mắt của không ít người xem khi cùng mang đến ca khúc cảm động viết về trẻ em bị ung thư",
                "link": "http://vietnamnet.vn/vn/giai-tri/nhac/xuc-dong-thi-sinh-giong-hat-viet-nhi-hat-ve-tre-ung-thu-403336.html",
                "pubDate": "08/10/2017 (GMT+7)",
                "image": "http://imgs.vietnamnet.vn/Images/2017/10/08/01/20171008012554-tvkavatar.jpg"
            }
        ];
        ds = new ListView.DataSource({rowHasChanged: (r1, r2) => r1 !== r2});
        this.state = {
            dataSource: ds.cloneWithRows(data)
        };
    }

    renderGrid(data) {
        return (
            <View style={styles.containerItem}>
                <Image
                    source={{uri: data.image}}
                    style={styles.imgArticle}/>
                <Text style={styles.titleArticle}>{data.title}</Text>
            </View>
        );
    }

    render() {
        return (
            <View style={styles.container}>
                <ListView
                    dataSource={this.state.dataSource}
                    renderRow={this.renderGrid.bind(this)}
                    pageSize={data.length}
                    contentContainerStyle={styles.containerListView}/>
            </View>
        );
    }
}

const styles = StyleSheet.create({
    container: {
        flex: 1
    },
    containerListView: {
        flexDirection: 'row',
        flexWrap: 'wrap'
    },
    containerItem: {
        height: height / 3.5,
        width: width / 2.2,
        borderColor: 'red'
    },
    imgArticle: {
        width: width / 2.5,
        height: height / 5,
        resizeMode: 'contain'
    },
    titleArticle: {
        color: 'red',
        fontSize: 14
    },
    descArticle: {
        fontSize: 11
    }
});
```
### React Native Lifecycle
1. Mounting
+ constructor(props)
+ componentWillMount()
+ render()
+ componentDidMount()
2. Updating
+ componentWillReceiveProps(nextProps): Kiểm tra props mới xem có sự thay đổi gì không, rồi làm cái gì đó
+ shouldComponentUpdate(nextProps, nextState): Ham này trả về giá trị true hoặc false.Nếu là flase thì: componentWillUpdate, render, componentDidUpdate không được chạy.
+ componentWillUpdate(nextProps, nextState)
+ render()
+ componentDidUpdate(PrevProps, prevState)
3. UnMounting
+ componentWillUnmount(): Chạy cuối cùng

### React FameLayout
```
import React, { Component } from 'react';
import { AppRegistry, StyleSheet, Text, View } from 'react-native';

export default class SampleApp extends Component{
  render(){
    return (
      <View style={styles.container}>
                <Text style={styles.topLeft}> Top-Left</Text>
                <Text style={styles.topRight}> Top-Right</Text>
        <Text>Center</Text>
        <Text style={styles.bottomLeft}> Bottom-Left</Text>
        <Text style={styles.bottomRight}> Bottom-Right</Text>
      </View>
    )};
};

const styles = StyleSheet.create({
  container: {
    flex: 1,
    justifyContent: 'center',
    alignItems: 'center',
    backgroundColor: '#F5FCFF',
    marginTop: 24
  },
  topLeft:{
    position: 'absolute',
    left: 0,
    top: 0
  },
    topRight:{
    position: 'absolute',
    right: 0,
    top: 0
  },
    bottomLeft:{
    position: 'absolute',
    left: 0,
    bottom: 0
  },
    bottomRight:{
    position: 'absolute',
     right: 0,
    bottom: 0
  }
});

// skip this line if using Create React Native App
AppRegistry.registerComponent('AwesomeProject', () => SampleApp);
```
### Radio Button
+ Cài đặt
```
$ npm i react-native-simple-radio-button --save
```
+ Ex:
```
import React, {Component} from 'react';
import {
    StyleSheet,
    ScrollView,
    Text,
    View,
} from 'react-native';
import RadioForm, {RadioButton, RadioButtonInput, RadioButtonLabel} from 'react-native-simple-radio-button';

export default class DemoRadioButton extends Component {
    constructor(props) {
        super(props);
        this.state = {
            types1: [{label: 'param1', value: 0}, {label: 'param2', value: 1}],
            value1: 0,
            value1Index: 0,
            value1_1: 0,
            value1_1Index: 0,
            types2: [{label: 'param1', value: 0}, {label: 'param2', value: 1}, {label: 'param3', value: 2},],
            value2: 0,
            value2Index: 0,
            types3: [{label: 'param1', value: 0}, {label: 'param2', value: 1}, {label: 'param3', value: 2},],
            value3: 0,
            value3Index: 0,
        }
    }

    render() {
        return (
            <View style={styles.container}>
                <ScrollView>
                    <Text style={styles.welcome}>React Native Simple Radio Button Demo</Text>
                    <Text style={styles.welcome}>1. Basic</Text>

                    <View style={styles.component}>
                        <RadioForm
                            ref="radioForm"
                            radio_props={this.state.types1}
                            initial={0}
                            formHorizontal={false}
                            labelHorizontal={true}
                            buttonColor={'#2196f3'}
                            labelColor={'#000'}
                            animation={true}
                            onPress={(value, index) => {
                                this.setState({
                                    value1: value,
                                    value1Index: index
                                })
                            }}
                        />
                        <Text>selected: {this.state.types1[this.state.value1Index].label}</Text>
                    </View>

                    <View style={styles.component}>
                        <Text style={styles.welcome}>No initial set</Text>
                        <RadioForm
                            initial={-1}
                            radio_props={this.state.types1}
                            onPress={(value, index) => {
                                this.setState({
                                    value1_1: value,
                                    value1_1Index: index
                                })
                            }}
                        />
                    </View>


                    <Text style={styles.welcome}>2. Advanced</Text>
                    <View style={styles.component}>
                        <RadioForm
                            formHorizontal={true}
                            animation={true}
                        >
                            {this.state.types2.map((obj, i) => {
                                var that = this;
                                var is_selected = this.state.value2Index == i;
                                return (
                                    <View key={i} style={styles.radioButtonWrap}>
                                        <RadioButton
                                            isSelected={is_selected}
                                            obj={obj}
                                            index={i}
                                            labelHorizontal={false}
                                            buttonColor={'#2196f3'}
                                            labelColor={'#000'}
                                            style={[i !== this.state.types2.length - 1 && styles.radioStyle]}
                                            onPress={(value, index) => {
                                                this.setState({value2: value})
                                                this.setState({value2Index: index});
                                            }}
                                        />
                                    </View>
                                )
                            })}
                        </RadioForm>
                        <Text>selected: {this.state.types2[this.state.value2Index].label}</Text>
                    </View>

                    <Text style={styles.welcome}>3. Pro</Text>
                    <View style={styles.component}>
                        <RadioForm formHorizontal={false} animation={true}>
                            {this.state.types3.map((obj, i) => {
                                var onPress = (value, index) => {
                                    this.setState({
                                        value3: value,
                                        value3Index: index
                                    })
                                }
                                return (
                                    <View key={i}>
                                        <RadioButton labelHorizontal={true} key={i}>
                                            <RadioButtonLabel
                                                obj={obj}
                                                index={i}
                                                onPress={onPress}
                                                labelStyle={{fontWeight: 'bold', color: '#2ecc71'}}
                                                labelWrapStyle={{}}
                                            />
                                            <RadioButtonInput
                                                obj={obj}
                                                index={i}
                                                isSelected={this.state.value3Index === i}
                                                onPress={onPress}
                                                buttonInnerColor={'#f39c12'}
                                                buttonOuterColor={this.state.value3Index === i ? '#2196f3' : '#000'}
                                                buttonSize={30}
                                                buttonStyle={{}}
                                                buttonWrapStyle={{marginLeft: 10,borderColor:'red',borderWidth:1}}
                                            />
                                        </RadioButton>
                                        <Text>.....</Text>
                                    </View>
                                )
                            })}
                        </RadioForm>
                        <Text>selected: {this.state.types3[this.state.value3Index].label}</Text>
                    </View>

                </ScrollView>
            </View>
        );
    }
}

const styles = StyleSheet.create({
    container: {
        flex: 1,
        alignItems: 'center',
        backgroundColor: '#F5FCFF',
    },
    welcome: {
        fontSize: 20,
        textAlign: 'center',
        marginTop: 20,
        marginBottom: 20,
    },
    instructions: {
        textAlign: 'center',
        color: '#333333',
        marginBottom: 5,
    },
    component: {
        alignItems: 'center',
        marginBottom: 50,
    },
    radioStyle: {
        borderRightWidth: 1,
        borderColor: '#2196f3',
        paddingRight: 10
    },
    radioButtonWrap: {
        marginRight: 5
    },
});
```
+ Ref
https://www.npmjs.com/package/react-native-simple-radio-button