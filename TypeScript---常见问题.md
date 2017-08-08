*  `declare interface 'MItemDetailSearchResultInfo'` 这样定义的类型，如果添加字段test， 需要重新启动webpack才不会报错  
  否则会报错  `error TS2339: Property 'test' does not exist on type 'MItemDetailSearchResultInfo'`

* moment.js的初始化  
  正确： `import moment from 'moment';`  
  错误： `import * as moment from 'moment';`    