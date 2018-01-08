### 概念
1. `width`:  组件的宽度，有可能是显式设置的`lbl.width = 100`，也有可能是测量的`lbl.setActualSize(100, xx)`
2. `measuredWidth`:  组件的默认宽度，在绘制周期的`measure()`方法里设置
3. `ExplicitWidth`:  组件的显示宽度，通过`lbl.width = 100` 设置，否则是`NaN`
4. `getExplicitOrMeasuredWidth()`: 返回组件的`ExplicitWidth` || `measuredWidth`

### 疑难
1. `measure()` 阶段如果组件在`createChildren()`没有显示设置宽度，`lbl.width`在测量之前是0, 应当取`measuredWidth`
2. `updateDisplayList()` 阶段实例
```
 trace(btn.height + " " + btn.getExplicitOrMeasuredHeight()) ;
 btn.height = 50;
 trace(btn.height + " " + btn.getExplicitOrMeasuredHeight()) ;
 输出为
 0 22
 50 50
```
```
 trace(btn.height + " " + btn.getExplicitOrMeasuredHeight()) ;
 btn.setActualSize(100, 50)
 trace(btn.height + " " + btn.getExplicitOrMeasuredHeight()) ;
 输出为
 0 22
 50 22
```
说明 显式或测量设置高度，都会改变组件的高度，显示设置高度后`getExplicitOrMeasuredHeight()` 返回值对应发生变化

