#### Navigator

导航器，主要实现应用在不同页面之间的跳转。导航器会建立一个路由栈，当要跳转到一个新的页面的时候会压栈`push`，当返回前一个页面时，则是出栈`pop`

##### 遇到的问题：invariant violation: Navigator is deprecated and has been removed from this package

![](https://img-blog.csdn.net/20170618160119886?watermark/2/text/aHR0cDovL2Jsb2cuY3Nkbi5uZXQvc2luYXRfMzQ2OTMxNDg=/font/5a6L5L2T/fontsize/400/fill/I0JBQkFCMA==/dissolve/70/gravity/SouthEast)

原因：react-native这个包中的Navigator已经被移除，而需要导入react-native-deprecated-custom-components这个包来使用Navigator，执行以下命令来进行包的引入工作

`yarn add react-native-deprecated-custom-components`

然后在使用Navigator的js文件中来进行引入

`import {Navigator} from 'react-native-deprecated-custom-components'`

#### 用法

Navigator能够正常使用需要以下几个步骤：

1. **initialRoute** 初始化路由
2. **configureSence** 配置场景动画
3. **renderScene** 渲染场景