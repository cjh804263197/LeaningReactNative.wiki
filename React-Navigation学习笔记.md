### React Navigation探究

经过了四天的ReactNative基础知识学习之后，可以在一个页面上绘制出想要的组件，而且还可以发送网络请求，得到相应数据之后将其在页面的相关组件上进行展示。但是纵观市面上所有的App，它们都是有多个页面组成的，并且页面之间还可以进行切换，但是从一个页面跳转到另一个页面该怎么办呢？答案就是使用React Navigation 在这里我以一个传统的登录模块来进行讲解，一步步的深入。

#### 安装

在项目中安装`react-navigation `

```
yarn add react-navigation
或者
npm install react-navigation
```

#### 简介

React Navigation中分为StackNavigator、TabNavigator以及DrawerNavigator三种导航器，它们分别有着不同的作用。

1. **StackNavigator**

   栈导航器，类似于iOS中的UINavigationController，主要是为应用提供了一种在屏幕之间切换并管理导航历史记录的方式。

2. **TabNavigator**

   选项卡导航器，类似于iOS中的UITabBarController，这也是移动开发中最长见的导航方式。

3. **DrawerNavigator**

   抽屉导航器，类似于QQ侧滑栏。

#### StackNavigator

通过`createStackNavigator(RouteConfigs, StackNavigatorConfig) `方法来返回一个React组件，一般我们将返回的这个组件作为应用程序的根组件。

```
/**
 * App.js
 */
import React, { Component } from 'react';
import {
  Platform,
  StyleSheet,
  View
} from 'react-native'
import { createStackNavigator } from 'react-navigation'
// 导入自定义的RouteConfigs
import RouteConfigs from './app/RouteConfig'
// 导入自定义的StackNavigatorConfig
import StackNavigatorConfig from './app/StackNavigatorConfig'

const Navigator = createStackNavigator(RouteConfig, StackNavigatorConfig)

export default class App extends Component {
  
  render() {
    return (
      <Navigator />
    )
  }
}
```

##### 参数一：RouteConfigs

路由配置，所有栈导航器中所使用的组件都必须在这里进行注册。

```
import MainDraw from './DrawerNavigator'
import Login from './pages/Login'
import About from './pages/About'
import Help from './pages/Help'
/*
   * --- 路由配置 ---
   * 所有组件都必须在这里注册
   * 在这里设置的navigationOptions的权限 > 对应页面里面的 static navigationOptions的设置 > StackNavigator()第二个参数里navigationOptions的设置
   * 该配置文件会在App.js里的StackNavigator(导航组件)里使用。
*/
const RouteConfig = {
  MainDraw: {
    screen: MainDraw,
    navigationOptions: ({navigation}) => ({header: null, gesturesEnable: true})// 此处设置了, 会覆盖组件内的`static navigationOptions`设置. 具体参数详见下文 
  },
  Login: {
    screen: Login,
    navigationOptions: ({navigation}) => ({header: null, gesturesEnable: true})// 此处设置了, 会覆盖组件内的`static navigationOptions`设置. 具体参数详见下文 
  },
  About: {
    screen: About, // 必要的参数,其余都是按需添加
    path: 'app/About', // 使用url导航时用到, 如 web app 和 Deep Linking
  },
  Help: Help // 简写，screen可以省略
}

export default RouteConfig
```

**navigationOptions**中属性如下，这里我只捡重点的描述，其余请参考[createStackNavigator](https://reactnavigation.org/docs/en/stack-navigator.html)：

* `title`: 导航栏标题（*可以用作headerTitle的后备字符串的字符串。此外，将用作tabBarLabel（如果嵌套在TabNavigator中）或drawerLabel（如果嵌套在DrawerNavigator中）的后备*）
* `header`: 导航栏对象，如果设置为null，则导航栏被隐藏
* `headerTitle`: 导航栏的标题, 可以是字符串也可以是个组件
* `headerBackTitle`: 左上角的返回键文字, 如果设置为null则隐藏label，默认是上一个页面的title
* `headerBackImage`: 左上角的返回键的图标
* `headerRight`: 设置显示在导航栏右侧的组件
* `headerLeft`: 完全自定义后退按钮
* `headerStyle`: 导航栏的样式
* `headerTitleStyle`: 导航栏的title组件的style
* `gesturesEnabled`: 是否可以使用手势来消除此屏幕(*在iOS上默认为true，在Android上为false*)

##### 参数二：StackNavigatorConfig

```

const StackNavigationConfig = {
    initialRouteName: 'Login', // 设置默认的页面组件，必须是上面已注册的页面组件
    navigationOptions: {  // 屏幕导航的默认选项, 也可以在组件内用 static navigationOptions 设置(会覆盖此处的设置)
      headerStyle: {
        backgroundColor: '#3CB371',
      },
      headerTintColor: '#fff',
      headerTitleStyle: {
        fontWeight: 'bold'
      }
    },
    mode: 'card',  // 页面切换模式, 左右是card(相当于iOS中的push效果), 上下是modal(相当于iOS中的modal效果)
    headerMode: 'float',// 导航栏的显示模式, screen: 有渐变透明效果, float: 无透明效果, none: 隐藏导航栏
    onTransitionStart: () => { console.log('导航栏切换开始') },  // 回调
    onTransitionEnd: () => { console.log('导航栏切换结束') }  // 回调
}

export default StackNavigationConfig
```

**StackNavigatorConfig**中属性如下，具体参考[createStackNavigator](https://reactnavigation.org/docs/en/stack-navigator.html)：

* `initialRouteName`:  设置初始的页面组件(name)，必须是RouteConfigs已注册的页面组件 
* `initialRouteParams`:  设置初试页面参数
* `initialRouteKey`:   设置初始路由的可选标识符
* `navigationOptions`:  设置用于屏幕的默认导航选项，通常我们希望可以在多个页面上以类似的方式配置标题栏就在这里设置
* `paths`: RouteConfigs里面路径设置的映射
* `mode`: 页面切换模式 
  * `card`:  普通app常用的左右切换 (*使用标准的iOS和Android屏幕转换，这是默认设置*)
  * `modal`:  上下切换 (*使屏幕从底部滑入这是一种常见的iOS模式只适用于iOS，对Android没有影响*)
* `headerMode`:  导航栏的显示模式
  * `float`:  无透明效果
  * `screen`:  有渐变透明效果
  * `none`:  隐藏导航栏
* `onTransitionStart`:  导航栏开始切换回调
* `onTransitionEnd`:  导航栏结束切换回调

#### 关键点

1. **navigationOptions优先级**

   设置在RouteConfigs中的navigationOptions的优先级>设置在页面组件内的navigationOptions的优先级>设置在StackNavigatorConfig中的navigationOptions的优先级

2. **页面跳转**

   * `navigation.navigate('RouteName') ` 若堆栈导航器中没有该路由，则将该路由推送到堆栈导航器中，并返回该页面组件；若堆栈导航器中已存在该路由，则返回堆栈导航器中现有的页面组件，并销毁该页面组件之后加入进来的页面组件
   * `navigation.push('RouteName')` 无论堆栈导航器中有没有该路由，都会将该路由推送到堆栈导航器中，并返回该页面组件
   * `navigation.goBack()` 返回堆栈导航器中的上一级路由所对应的页面组件
   * `navigation.popToTop()` 返回堆栈导航器中的第一个路由所对应的页面组件

#### TabNavigator

通过`createBottomTabNavigator(RouteConfigs, BottomTabNavigatorConfig)` 方法来返回一个React组件，该组件可以作为应用程序的根组件来使用，也可以配置在StackNavigator中的RouteConfigs中作为一个路由来使用，推荐采取第二种用法。

```
import React, {Component} from 'react'
import {Image, StyleSheet} from 'react-native'

import { createBottomTabNavigator } from 'react-navigation'
import Home from './pages/Home'
import Live from './pages/Live'
import Video from './pages/Video'
import Mine from './pages/Mine'
// 创建并导出一个React组件
export default MainTab = createBottomTabNavigator({
  Home: {
    screen: Home,
    navigationOptions: ({navigation}) => ({
      //这里设置Tabbar不同页面可能会不同的属性
      tabBarVisible: true,
      tabBarLabel:'首页',
      tabBarIcon:(({tintColor, focused}) => {
        return(
          <Image
            source={require('../assets/images/i_home.png')}
            style={[{tintColor: tintColor},styles.tabbarImage]}
          />
        )
      })
    })
  },
  Live: {
    screen: Live,
    navigationOptions: ({navigation}) => ({
      //这里设置Tabbar不同页面可能会不同的属性
      tabBarVisible: true,
      tabBarLabel:'直播',
      tabBarIcon:(({tintColor, focused}) => {
        return(
          <Image
            source={require('../assets/images/i_live.png')}
            style={[{tintColor: tintColor},styles.tabbarImage]}
          />
        )
      })
    })
  },
  Video: {
    screen: Video,
    navigationOptions: ({navigation}) => ({
      //这里设置Tabbar不同页面可能会不同的属性
      tabBarVisible: true,
      tabBarLabel:'视频',
      tabBarIcon:(({tintColor, focused}) => {
        return(
          <Image
            source={require('../assets/images/i_video.png')}
            style={[{tintColor: tintColor},styles.tabbarImage]}
          />
        )
      })
    })
  },
  Mine: {
    screen: Mine,
    navigationOptions: ({navigation}) => ({
      //这里设置Tabbar不同页面可能会不同的属性
      tabBarVisible: true,
      tabBarLabel:'我的',
      tabBarIcon:(({tintColor, focused}) => {
        return(
          <Image
            source={require('../assets/images/i_mine.png')}
            style={[{tintColor: tintColor},styles.tabbarImage]}
          />
        )
      })
    })
  }
}, {//这里设置的是一般情况下Tabbar共同的属性
  initialRouteName:'', // 设置默认的页面组件
  backBehavior:'none', // 按 back 键是否跳转到第一个Tab(首页)， none 为不跳转
  tabBarOptions:{
    activeTintColor:'#d81e06', // label和icon的前景色 活跃状态下（选中）
    inactiveTintColor:'#515151', // label和icon的前景色 不活跃状态下(未选中)
    labelStyle:{
        fontSize: 12,
    } //label的样式
  }
})

const styles = StyleSheet.create({
  navigatorTitle:{
      fontSize:17,
      color:'white',
  },
  navigator:{
      backgroundColor:'#d81e06',
  },
  tabbarImage:{
      width:25,
      height:25,
      marginBottom:-3,
  }
})
```

#####  参数一：RouteConfigs

* `title`: 可以用作headerTitle和tabBarLabel的后备的通用标题
* `tabBarVisible`: 当前tabbar是否显示，默认为true
* `tabBarIcon`: 设置当前tabbar的图标
* `tabBarLabel`: 设置tabbar的标题
* `tabBarButtonComponent`: 自定义tabbar button组件
* `tabBarButtonComponent`: tabbar点击事件，回调函数参数events对象中包含有
  * `navigation`: screen组件传来的props中的navigation对象
  *  `defaultHandler `: 默认处理事件

##### 参数二：BottomTabNavigatorConfig

* `initialRouteName`: 设置初始的页面组件(name)，必须是RouteConfigs已注册的页面组件 
* `order`: 通过一个存有route name的数组来设置选项卡的顺序，根据数组的下标
* `paths`： 提供routeName到path config的映射，它覆盖routeConfigs中设置的路径
* `backBehavior`: 按 back 键是否跳转到初始的Tab(首页)， none 为不跳转，默认为跳转到设置的初试页面组件
* `tabBarOptions`: 具有以下属性的对象
  * `activeTintColor`: label和icon的前景色 活跃状态下（选中）
  * `activeBackgroundColor`: 活跃状态下（选中）选项卡的的背景色
  * `inactiveTintColor`: label和icon的前景色 不活跃状态下(未选中)
  * `inactiveBackgroundColor`: 不活跃状态下（未选中）选项卡的的背景色
  * `showLabel`: 是否显示选项卡的Label标题，默认为true显示
  * `showIcon`: 是否显示选项卡的Icon图标，默认为true显示
  * `style`: TabBar的样式对象
  * `labelStyle`: 选项卡的Label样式对象
  * `tabStyle`: 选项卡的样式对象
  * `allowFontScaling`: 选项卡Label的大小是否随着字体的大小而改变，默认是true

#### DrawerNavigator

通过`createDrawerNavigator(RouteConfigs, DrawerNavigatorConfig)` 方法来返回一个React组件，该组件可以作为应用程序的根组件来使用，也可以配置在StackNavigator中的RouteConfigs中作为一个路由来使用，推荐采取第二种用法。

```
import React, {Component} from 'react'
import {Image, StyleSheet} from 'react-native'
import { createDrawerNavigator } from 'react-navigation'
import MainTab from './TabNavigator'
import About from './pages/About'
import Help from './pages/Help'

export default MainDraw = createDrawerNavigator({
  MainTab: {
    screen: MainTab,
    navigationOptions: ({navigation}) => ({
      drawerLabel: '主界面',
      drawerIcon: (({focused, tintColor}) => {
        return(
          <Image
            source={require('../assets/images/i_home.png')}
            style={[{tintColor: tintColor},styles.drawerImage]}
          />
        )
      })
    })
  },
  About: {
    screen: About,
    navigationOptions: ({navigation}) => ({
      drawerLabel: '关于',
      drawerIcon: (({focused, tintColor}) => {
        return(
          <Image
            source={require('../assets/images/i_user.jpg')}
            style={[{tintColor: tintColor},styles.drawerImage]}
          />
        )
      })
    })
  },
  Help: {
    screen: Help,
    navigationOptions: ({navigation}) => ({
      drawerLabel: '帮助',
      drawerIcon: (({focused, tintColor}) => {
        return(
          <Image
            source={require('../assets/images/i_live.png')}
            style={[{tintColor: tintColor},styles.drawerImage]}
          />
        )
      })
    })
  },
}, {
  drawerWidth: 200, // 抽屉的宽度
  drawerPosition: 'left', // 抽屉在左边还是右边 默认是左边
  // contentComponent: CustomDrawerContentComponent,  // 自定义抽屉组件
  contentOptions: {
    initialRouteName: MainTab, // 默认页面组件
    activeTintColor: 'white',  // 选中文字颜色
    activeBackgroundColor: '#ff8500', // 选中背景颜色
    inactiveTintColor: '#666',  // 未选中文字颜色
    inactiveBackgroundColor: '#fff', // 未选中背景颜色
    style: {  // 样式
    }
  }
})

const styles = StyleSheet.create({
  drawerImage:{
      width:25,
      height:25
  }
})
```

##### 参数一：RouteConfigs

* `title`: 可以用作headerTitle和drawerLabel的后备的通用标题
* `drawerLabel`: 设置标题内容
* `drawerIcon`: 设置图标

##### 参数二: DrawerNavigatorConfig

* `drawerWidth`: 抽屉的宽度
* `drawerPosition`: 抽屉的位置，`left`和`right`，默认是`left`
* `useNativeAnimations`: 是否启用原生动画，默认是`true`
* `drawerBackgroundColor`:  抽屉的背景颜色，默认是`white`
* `initialRouteName`: 初试路由Name
* `order`: 通过一个存有route name的数组来设置选项卡的顺序，根据数组的下标
* `paths`： 提供routeName到path config的映射，它覆盖routeConfigs中设置的路径
* `backBehavior`: 按 back 键是否跳转到初始的Tab(首页)， none 为不跳转，默认为跳转到设置的初试页面组件
* `contentComponent`: 自定义抽屉组件
* `contentOptions`:  DrawerItems的内容选项
  * `items`: 重写路由数组
  * `activeItemKey`: 活动路由的key
  * `activeTintColor`:  label和icon的前景色 活跃状态下（选中）
  * `activeBackgroundColor`: 活跃状态下（选中）label的背景色
  * `inactiveTintColor`: label和icon的前景色 不活跃状态下(未选中)
  * `inactiveBackgroundColor`: 不活跃状态下（未选中）label的背景色
  * `onItemPress(route)`: item被点击时的事件
  * `itemsContainerStyle`: item的容器样式
  * `itemStyle`: item样式对象(包含图标或标签)
  * `labelStyle`: 当您的标签是字符串时，样式对象覆盖容器部分中的文本样式
  * `activeLabelStyle`: 自定义激活状态下Label的样式
  * `inactiveLabelStyle`: 自定义未激活状态下Label的样式
  * `iconContainerStyle`: 图标容器的样式

#### Demo

![](http://ww1.sinaimg.cn/large/d8f33188ly1fs8m1wwhvfg20dk0qyb2c.gif)

![](http://ww1.sinaimg.cn/large/d8f33188ly1fs9r7i514tg20dh0pbhdt.gif)

[项目1地址](https://github.com/cjh804263197/LeaningReactNative/tree/7f69b6f9659e821239bbff034e7241a4c8c14171)

[项目2地址](https://github.com/cjh804263197/LeaningReactNative/tree/2a5ee098fadb94c2cbf3021da7cae46e5b75a6f7)

#### 参考

[参考：ReactNavigation官方文档](https://reactnavigation.org/docs/en/drawer-navigator.html)

[参考：ReactNavigation中文文档](https://reactnavigation.org/docs/zh-Hans/getting-started.html)

[参考博客：react-navigation 使用详解（基础篇）](https://blog.csdn.net/u013718120/article/details/72357698)

