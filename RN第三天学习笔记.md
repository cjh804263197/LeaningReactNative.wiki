#### Flexbox布局

**伸缩项目的属性**

1. **order**  定义项目的排列顺序，数值越小，排列越靠前，默认值为0 语法：order: 整数值

2. **flex-grow**  定义伸缩向的放大比例，默认值为0，即表示如果存在剩余空间，也不放大 语法： flex-grow: 整数值

3. **flex-shrink**  定义伸缩项目的收缩能力，默认值为1 语法： flex-shrink: 整数

4. **flex-basis**  用来设置伸缩项目的基准值，剩余的空间按比率进行伸缩 语法：flex-basis: length | auto，默认值为auto

5. **flex**  是flex-grow flex-shrink flex-basis这三个属性的缩写

6. **align-self**  用来设置单独的伸缩项目在交叉轴上的对齐方式，会覆盖掉默认的对齐方式

   `align-self: auto`  默认值，什么都不做改变

   `align-self: flex-start`  沿侧轴的起始位置对齐

   `align-self: flex-end`  沿侧轴的终止位置对齐

   `align-self: center`  在侧轴的中间位置对齐

   `align-self: baseline`  基准线对齐

   `align-self: stretch`  如果侧轴为垂直方向的话，只有再不设置高度的情况下，才能看到效果；如果侧轴为水平方向的话，只有在不设置宽度的情况下，才能看到效果

#### 在ReactNative中使用Flexbox布局

在ReactNative目前主要支持Flexbox的如下6个属性:

1. **alignItems**  与**align-items**一致，唯一的区别就是在ReactNative中采用了驼峰式的写法，没有base-line
2. **alignSelf**  与**align-self**一致，但是没有base-line  
3. **flex** 与**flex**一致
4. **flexDirection**  与**flex-direction**大致一致，唯一的区别就是在RN中的默认值是column
5. **flexWrap**  与**flex-wrap**一致
6. **justifyContent**  与**justify-content**一致

####  React中循环输出组件

循环输出组件共有两种方式，第一种是组件内部有需要循环输出的组件，第二种是组件整体都是要被循环输出的

```
class TestScrollView extends Component {
  constructor (props) {
    super(props)
    this.state ={
      imgs :[
        {
          uri: 'https://facebook.github.io/react-native/img/header_logo.png'
        },
        {
          uri: 'https://facebook.github.io/react-native/img/header_logo.png'
        },
        {
          uri: 'https://facebook.github.io/react-native/img/header_logo.png'
        },
        {
          uri: 'https://facebook.github.io/react-native/img/header_logo.png'
        }
        // require('./img/header_logo.png'),
        // require('./img/header_logo.png'),
        // require('./img/header_logo.png'),
        // require('./img/header_logo.png')
      ]
    }
  }

  render () {
   // 第一种方式
    const item1 = (
      <View>
        <Text style={{fontSize: 96}}>Item1</Text>
        {this.state.imgs.map((pic, index) =>
            <Image key={index} source={pic} style={{width: 100, height: 100}}/>
          )}
      </View>
    )
    // 第二种方式
    const item2 = this.state.imgs.map((pic, index) =>
      <Image key={index} source={pic} style={{width: 100, height: 100}}/>
    )
    return (
      <ScrollView>
        {item1}
        <Text style={{fontSize: 96}}>Item2</Text>
        {item2}
      </ScrollView>
    )
  }
}
```

在这里需要注意的一点就是<Image>组件在加载本地图片的时候`source`属性中需要用`require`来引入图片，通过这种方式引用的图片资源包含图片的尺寸（宽度，高度）信息。当<Image>组件在加载网络图片的时候，如果不设置宽和高，图片是显示不出来的。

#### ReactNative中FlatList、SectionList与网络请求

##### React常用生命周期

1. `constructor(props)`

   组件的构造函数，在组件装载之前调用，**一般用于实例化state**。

2. `componentWillMount()`

   在组件发生装载之前调用，其处于`constructor()`构造函数之后，`render()`函数之前，因此在改钩子函数中修改state，**不会导致组件的重新渲染**。

3. `render()`

   render()函数主要返回所要渲染组件的内容，是必需要实现的钩子函数。

4. `componentDidMount()`

   当组件被装载完成之后会被调用，其处于`render()`函数之后，因此在该钩子函数中修改state会导致组件重新渲染，**一般用于发送网络请求**

通过上面的常用生命周期我们可以得知，我们可以在`constructor()`中初始化当前组件内state，在`componentDidMount()`中发送网络请求，当请求完成之后来更新state，此时state发生变化会引起组件重新渲染，从而请求到的数据会渲染到组件上。
![](http://ww1.sinaimg.cn/large/d8f33188ly1fs70hda0hyj20kk0p0dhq.jpg)
