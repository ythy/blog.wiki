# 注意事项
1. 相同元素删除后再添加， 原选择无效，  

       const $elem = $('span');  
       $elem.empty();  
       $('span').appendTo('body');  
    `$elem` 此时无效 
     