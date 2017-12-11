flex属性分三个部分

### flex-grow 
如何填充一行的剩余空间
* 0 (Default value) Do not stretch. Either size to element's content width, or obey flex-basis.
* 1  Stretch.
* ≥2 (integer n): Stretch. Will be n times the size of other elements with flex-grow: 1 on the same row. 
### flex-shrink 
元素超出一行空间的时候，缩放的比例, **当子元素设置flex-shrink为0时，可以超出容器宽度**  
works similarly to flex-grow: it dictates how much the element should shrink when the sum of initial/original widths on the same row exceeds the available space along the cross axis.   
Setting it to 0 prevents collapsing beyond their minimum widths (usually restricted by content in each element), while dimensionless integer values allows collapsing: 1 will enable collapsing, and n allows you to set ratios on how far each element collapses relative to 1
例：
```
#main {
    width: 300px;
    height: 100px;
    border: 1px solid #c3c3c3;
    display: flex;
}

#main div {
    flex-grow: 1;
    flex-shrink: 1;
    flex-basis: 110px;
}

#main div:nth-of-type(1) {
    flex-shrink:4;
}

<div id="main">
  <div style="background-color:coral;"></div>
  <div style="background-color:lightblue;"></div>
  <div style="background-color:khaki;"></div>
</div>
```
行宽为300， 3个子元素宽默认110，`flex-shrink`属性 分别为 `4 1 1`  
子元素总宽度为330，超过了行宽300，超出的30部分通过 `4 1 1`的比例进行压缩，后得到的宽度比为` 20 5 5 `  
3个子元素分别减去这个压缩的数值后，由`110 110 110`变为 `90 105 105`,合计300，计算完成。 

### flex-basis
设置元素初始宽度
When you set conflicting `width` and `flex-basis`, `flex-basis` is used. Actually, the only time width is used is when flex-basis is set to auto, which is default. Set it to whatever and it will apply. 

### conclusion
实际应用当中 `flex: 1` 的容器如果不设置 `overflow: hiddwn`的话 容器子元素过宽或者过高，容器实际宽度或高度是会按子元素伸缩的