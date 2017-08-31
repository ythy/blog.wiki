> 常用选择操作
```
var data:XML = <result name="w" >
	        <datafrom>
		  20170830
	        </datafrom>
	        <datato>
		  20170930
	        </datato>
                <item id="1">
                  hoo  
                </item>
                <item id="2">
                  woo
                </item>
              </result>
```
选取 `20170830` : `data.datafrom`  
选取 `w` : `data.@name`  
选取 `hoo` : `data.item.(@id==1)[0]`