## transition过渡动画暂停实现
### 1.背景介绍
在做杜亚智能窗帘面板项目的过程中遇到一个需求就是要求点击面板中暂停按钮就需要面板窗帘动画停止，由于transition本身是不提供暂停的，所以我也想了很多种方案去计算动画位置（例如：通过transition渐变动画进行的时间去计算等），都极其繁琐。
### 2.实现
实现这个效果有两种方案
#### （1）通过添加移除class样式
> 实现原理使用HTML DOM getElementById() 方法找到对应元素
> 使用`window.getComputedStyle`获取元素的所有CSS属性的值
> 再使用`getPropertyValue`获取指定的 CSS 属性的值
> 将获取到的属性值给对应元素赋值
> 最后移除带有`transition`的class

* PS.如果需要再次过渡动画添加上有`transition`的class就可以了
注意transition如果过渡margin、width属性可能会出现抖动的效果，最好是使用transform属性里的 2D 或 3D 转换实现

##### html代码
```js
<div class='box'></div> 
<button class='toggleButton' value='play'>Play</button>
```
##### css代码
```js
.box {
  margin: 30px;
  height: 50px;
  width: 50px;
  background-color: blue;
}
.box.horizTranslate {
  -webkit-transition: 3s;
  -moz-transition: 3s;
  -ms-transition: 3s;
  -o-transition: 3s;
  transition: 3s;
  margin-left: 50% !important;
}
```
##### js代码
```js
var boxOne = document.getElementsByClassName('box')[0],

document.getElementsByClassName('toggleButton')[0].onclick = function() {
  if(this.innerHTML === 'Play') { 
    this.innerHTML = 'Pause';
    boxOne.classList.add('horizTranslate');
  } else {
    this.innerHTML = 'Play';
    var computedStyle = window.getComputedStyle(boxOne),
        marginLeft = computedStyle.getPropertyValue('margin-left');
    boxOne.style.marginLeft = marginLeft;
    boxOne.classList.remove('horizTranslate');    
  }  
}
```
#### （2）通过再次设置过渡
> 第二种方式实现原理与第一种大致相同
> 也是先使用HTML DOM getElementById() 方法找到对应元素
> 使用`window.getComputedStyle`获取元素的所有CSS属性的值
> 再使用`getPropertyValue`获取指定的 CSS 属性的值
> 与第一种方式不同的是这里不是给元素赋值而是通过获得的属性值设置执行渐变
##### html代码
```js
<div id="major-left" class='major-shade-left' :style="{transform: `translateX(${translate_left}rem)`}"></div>
<div id="major-right" class='major-shade-right' :style="{transform: `translateX(${translate_right}rem)`}"></div>
```
##### css代码
```js
.major-shade-left{
    position: absolute;
    top:0;
    left: 0;
    width: 51%;
    height: 195px;
    background: linear-gradient(rgba(18, 255, 194, 0.9), rgba(18, 255, 194, 0.4));
}
.major-shade-right{
    position: absolute;
    top: 0;
    right: 0;
    width: 51%;
    height: 195px;
    background: linear-gradient(rgba(18, 255, 194, 0.9), rgba(11, 20, 18, 0.4));
}
```
##### js代码
```js
let majorLeft = document.getElementById("major-left");
let computedStyle = window.getComputedStyle(majorLeft);
let transform = computedStyle.getPropertyValue('transform');
// 获取在X轴的变化程度
let translateX = transform.split('(')[1].split(')')[0].split(',')[4];
let rem = window.screen.availWidth / 10;
let distance = translateX / rem;
this.translate_left = -(distance / 0.0328);
this.translate_right = distance / 0.0328;
```