```
setPagerListenerAndPlugins(pagerData:LBSearchStoreListResultInfo):void{
    $(document).on('click', '#lastPage', null, ():void=>{
      this.onSearch(pagerData.startIndex - this.mPageSize);
    });
}
```
上述方法`setPagerListenerAndPlugins`执行多次后, 每次`Click`都会触发监听及`onSearch`多次.

正确做法是先清除监听:
```
setPagerListenerAndPlugins(pagerData:LBSearchStoreListResultInfo):void{
    $(document).off('click', '#lastPage');
    $(document).on('click', '#lastPage', null, ():void=>{
      this.onSearch(pagerData.startIndex - this.mPageSize);
    });
}
```