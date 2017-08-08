*  `declare interface 'XXX'` 接口声明增加新字段不会立刻生效。 需要重启Webpack.  
  例： 添加字段test，报错：
  `error TS2339: Property 'test' does not exist on type 'XXX'`

* moment.js的初始化  
  正确： `import moment from 'moment';`  
  错误： `import * as moment from 'moment';`    