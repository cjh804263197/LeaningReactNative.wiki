#### React有以下三个特点：

* 作为mvc中的View层
* 虚拟DOM 亮点，是React最重要的一个特性，放进内存中进行最小的更新视图，diff算法
* 数据流 单项数据流 

#### JSX

通俗的将就是通过jSXTransformer.js以及browser.js，将JSX转译为js和html的工具

#### React组件的声明周期

getInitialState 组件的初试状态，用来设置this.state中有哪些变量

componentDidMount 组件完成装载时

componentWillUnmount 组件将被卸载时

render 渲染视图

#### this.state

组件内的变量，相当于Vue中的data

#### this.props

父组件向子组件传值独享，相当于Vue中的props

#### Flexbox布局

flexbox由伸缩容器（container）和伸缩项目（item也就是伸缩容器中放的东西）组成，伸缩容器由主轴和交叉轴（侧轴）组成（类似于坐标系），主轴既可以是水平轴，也可以是垂直轴，主轴和侧轴是相互垂直的关系

##### 伸缩容器的属性

1. **display**

   `display: flex` 块级伸缩容器

   `display: inline-flex` 行内级伸缩容器

2. **flex-direction**  指定主轴的方向

   `flex-direction: row` 主轴为水平方向从左到右

   `flex-direction: row-reverse` 主轴为水平方向从右到左

   `flex-direction: column` 主轴为垂直方向从上到下

   `flex-direction: column-reverse` 主轴为垂直方向从下到上

3. **flex-wrap** 指侧轴的方向，当伸缩容器在主轴线方向控件不足的情况下，是否换行以及该如何换行

   `flex-wrap: nowrap` 伸缩容器在主轴线方向控件不足的情况下不会换行，但是会压缩伸缩项目的体积

   `flex-wrap: wrap`  伸缩容器在主轴线方向控件不足的情况下会换行（从上到下），从而保持伸缩项目的体积

   `flex-wrap: wrap-reverse` 伸缩容器在主轴线方向控件不足的情况下会换行（从下到上），从而保持伸缩项目的体积

4. **flex-flow** 是**flex-direction**和**flex-wrap**的缩写版本，它同时定义了伸缩容器的主轴和侧轴，其默认值为`flex-flow: row nowrap`

5. **justify-content** 用来定义伸缩项目在主轴线的对齐方式

   `justify-content: flex-start`  默认值，沿主轴线的起始位置对齐

   `justify-content: flex-end`  沿主轴线的终止位置对齐

   `justify-content: center`   在主轴线的中间位置对齐

   `justify-content: space-between`   伸缩项目平均分布在主轴线上

   `justify-content: space-around`   伸缩项目位于各行之前、之间、之后都留有空白的容器内

   ![](http://ww1.sinaimg.cn/large/d8f33188ly1fs3wzl5au2j20p80cadfs.jpg)

6. **align-items** 用来定义伸缩项目在侧轴上的对齐方式

   `align-items: flex-start`  默认值，沿侧轴的起始位置对齐

   `align-items: flex-end`  沿侧轴的终止位置对齐

   `align-items: center`  在侧轴的中间位置对齐

   `align-items: baseline`  基准线对齐

   `align-items: stretch`   伸缩项目在容器里拉伸

![](http://ww1.sinaimg.cn/large/d8f33188ly1fs3wzye1nvj206c0o40t0.jpg)

7. **align-content** 用来调整伸缩项目出现换行后在交叉轴上的对齐方式

   `align-content: flex-start`  伸缩项目出现换行后沿测轴线的起始位置对齐

   `align-content: flex-end`  伸缩项目出现换行后沿测轴线的终止位置对齐

   `align-content: center`  伸缩项目出现换行后在测轴线的中间位置对齐

   `align-content: space-between`  伸缩项目出现换行后平均分布在测轴线上

   `align-content: space-around`   伸缩项目出现换行后分布于各行之前、之间、之后都留有空白的容器内

   `align-content: stretch`  默认值

![](http://ww1.sinaimg.cn/large/d8f33188ly1fs3x5a7l3hj20520nimx7.jpg)