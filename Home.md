# Jquery  
* [[target vs currentTarget|Jquery---target-vs-currentTarget]] 
* [[check if an element is hidden|jquery---:visible]]
* [[width vs innerWidth etc. |Jquery---width]]
* [[父容器高度为0常见情况|Jquery---父容器高度0]]
* [[选择器常见问题|Jquery---选择器]]
* `window.open` 不能隐藏地址栏
* [Datepicker](https://github.com/fengyuanchen/datepicker) 控件不能引用src文件夹下的CSS 
* _:selected_ Selector `$( "select option:selected" )` 
* [[重复监听BUG|Jquery---重复监听]]
* [[radio操作|Jquery---radio]]
* [[.prop() vs .attr()|.prop()-vs-.attr()]]
* [[接收POP返回值|window.opener]]
* [[标签属性值要用引号扩起|标签属性值要用引号]]
* `import 'babel-polyfill';` 全局针对函数内起效， 函数外需要单独引用
* **[[Jquery3.0 迁移|Jquery--版本3迁移]]**
# CSS
* `display: none` 不能正确测量高度
* [[disable-the-hyperlink|disable-the-hyperlink]]
* `height: auto !important;` 设置CSS最高优先级
* `E + F`  选择器中`F`不能是组合选择 `例： div input`
* [[Vertical-align|Vertical-align-middle]]
* [[CSS Cascading|CSS-Cascading]]
* [[white-space用法|white-space-property]]
* [[text-transform用法|text-transform]]
* [[Inline Style说明|CSS-Inline-Style]]
* 背景透明： `background-color: transparent;`
* `height:100%` 有效的条件：所有的父容器~`body`都设置高度
* 屏蔽鼠标事件冒泡 `pointer-events: none;`
* `flex:1;` 在IE下会向下继承，子元素不需要此属性的需要设置`flex: none`恢复
* [[flex属性详解|CSS-flex]]
* [[scrolltop return 0|CSS-scrolltop-return-0]]
* 由于伪元素是CSS生成的，不在DOM中，所以JS不能操作pseudo element
* IE浏览器里 `flex: 1 0 0px` 这里的`flex-basis: 0px` 不能简写成`flex: 1 0 0p`
# ECMAScript
* [[promise chains 项目应用|ECMAScript---Promise-chains]] 
* [[Array Sort|ECMAScript---Array-Sort]]
* [[block-scoped|ECMAScript---block-scoped]]
* [[Function.name 的错误使用|Function.name--BUG]]
* `Map Constructor argument: new Map(iterable) ` IE 不支持
* [[setTimeout常见问题|setTimeout]]
* [[闭包理解|闭包理解]]
* [[this 深入理解|js-this]]
* 日期初始化格式 `new Date('1995-12-17T03:24:00');` IE需要`T`间隔
* `elem.ontouchstart=callback` 无效时，用`elem.addEventListener('touchstart', callback)`
* `new date('2011-01-01T10:11:30Z')` 格式化在chrome浏览器会加时区换算 比实际多8小时
* For `key-related` events, `which` relates to the key that has been pressed.returns the same value as the event's `keyCode` property
* [[ECMAScript-Annotate|ECMAScript-Annotate]]
* The `await` operator is used to wait for a `Promise`. It can only be used inside an `async` function. 因此，`await`的返回值就是`promise`中`resolve`的值
# TypeScript 
* [[常见问题汇总|TypeScript---常见问题]] 
* [[generic keyof T|TypeScript---:-keyof-T]] 
* [[Nullable types|TypeScript---Nullable-types]]
* [[‘cannot find module XXX’ 解决方式|TypeScript---:--module-resolution]]
* [[Declare Keyword|TypeScript-Declare-Keyword]]
* `sublime` 快捷键 `ctrl + b` 会编译所有`.ts/.tsx`文件
* [[generic new函数声明方式|generic-new]]
* [[Decorators|TypeScript--Decorators]]
* [[T in Function|TypeScript---:--T-in-Function]]
# React
* [[React TypeScript 整合问题汇总|React-TS-整合问题]]
* [[React findDOMNode() type |React-findDOMNode()]]
* `JSX`事件监听`event`类型为 `React.MouseEvent<HTMLButtonElement>`
* `tsx`文件解析`object rest spread` 需要[bable插件](https://babeljs.io/docs/plugins/transform-object-rest-spread/)
* [[tsx 控件文件结构|tsx-控件结构]]
* [[component typescript declaration|React--组件TS声明]]
* `div props` 接口声明格式为 `interface MyProps extends React.HTMLAttributes<HTMLDivElement>`
* [[Refs Must Have Owner错误处理|React--ERROR:-Refs-Must-Have-Owner]]
* 采用`react-router`后 `static` 页面跳转间变量全局共享, 需要手动清除
* 引用的控件上调用原生属性/方法， 控件最外层内一定要加上`{...this.props}`, 否则无效
* [[单元测试|React-UnitTest]]
# Flex 
* [[wmode|Flash---wmode]]
* [[Auto resize image to fill box|Flex---Images-fill-box]]
* [[AIR 横版打印|AIR--横版打印]]
* [[XML操作|Flex---XML操作]]
* `parseInt('11001001',2)` 方法是无符号操作
* [[Bindable 解析|Flex-bindable]]
* [[metadata event解析|flex-metadata-event]]
* [[控件基础|Flex-Component-Basic]]
* [[控件测量基础|Flex-measure深入]]
* [[垃圾回收|Flex-GC]]
* [[debug|Flash-debug]]
# Android
* [[Android 模拟点击实例|Android-模拟点击]]
* [[Android 模拟键盘输入|Android-模拟键盘输入]]
* [[Android Notification|Android--Notification]]
* [[Android 常驻Service|Android-常驻Service]]
* [[Android 截屏|Android-截屏]]
* [[getWidth() return 0|Android-getWidth=0]]
* [[setLayoutParams 注意事项 |Android-setLayoutParams]]
* [[Android 获取已运行程序列表|Android-获取已运行程序列表]]
* [[getApplicationContext() 导致异常|Android-Context]]
* [[音量控制|Android-音量控制]]
* [[Android Studio EGL_BAD_MATCH错误|Android--EGL_BAD_MATCH]]
* [[android:noHistory 用法|Android-android:noHistory]]
* [[onActivityResult() 不触发的原因|Android-onActivityResult-not-triggered]]
* [[Android 5以上 免Root截屏|Android-免Root截屏]]
* [[How To Scan A Created File|Android-Scan-Media-Files]]
* [[Android 手电筒小程序|Android 手电筒小程序]]
* [[cancel postDelays|Android-cancel-postDelays]]
* Service中不能弹出Dialog
* 模拟器Menu快捷键： `Ctrl + M`
* Remove activity from recent tasks : `android:excludeFromRecents="true"`
* Smali语法参考地址：[dalvik_opcodes](http://pallergabor.uw.hu/androidblog/dalvik_opcodes.html)
# Webpack
* [[WebPack 汇总|WebPack]]
* [[webpack plugin开发注意事项|webpack-plugins]]
* [[web项目 gzip 优化资源|gzip]]
* [[WebPack source map|ECMAScript---source-map]]
* [[Expose-Loader|WebPack-Expose-Loader]]
* [[common-chunk 组合 vendor-chunk|WebPack-common-chunk-and-vendor-chunk]]
# Others
* [[Git 操作|git]]
* [[SVN 保留Log改名|SVN--改名]]
* [[SQL练习|SQL练习]]
* sublime设置indent: `"tab_size": 2,`
* [[Sublime Column Selection|Sublime-Column-Selection]]
* [[Sublime shotcuts|Sublime--shotcuts]]
* [[& 0xFF 运算详解|Java-与运算-0xFF]]
* `moment.js` 24小时制用`H/HH` 12小时制用`h/hh`
* [[.bat文件操作|Bat操作]]
* [[SVN pre-commit |SVN-pre-commit-hook]]
* [[Sublime indent two spaces per tab|Sublime-indent-two-spaces]]
* [[.bat >重定向详解|Bat-重定向]]
* [[.bat文件名用系统命令导致的BUG|Bat-文件名用系统命令导致的BUG]]
* .bat `( set m=true )` 加上括号的话 会将`m`设置为`"true "` 加上括号前的所有空格
* `&&`操作符的优先级比`||`操作符要高
* Intellij Debugger 跳转下一断点的快捷键：`alt + F9`